# UR_Blink_Project — Handoff Técnico & Plano de Execução

## 1. Contexto do Projeto & Ambiente
* **Projeto:** UR_Blink_Project (protótipo indie em **Unreal Engine 5.8**, mecânica principal de lançar uma faca/kunai e teleportar/blink para o local de impacto).
* **Caminho local:** `E:\Unreal\Projetos\UR_Blink_Project 5.8 5.8\`
* **Repositório / Git:** GitHub (`carnide`), branch ativa **`fix/blink-aim-throw`** (criada a partir de `ai-cleanup-baseline`).
* **Assets e Componentes Principais:**
  * `BP_MainCharacter` — gere o estado de mira, o ciclo de vida da faca na mão e as montagens de animação.
  * `BP_Knife` — ator de projétil contendo o mesh `throwing_knife` (física, colisão e lógica de impacto/blink).
  * `IMC_Default` — *Input Mapping Context* com `IA_Aim` (RMB) e `IA_Throw` (LMB), ambos **sem triggers extra**.
  * **Variáveis em `BP_MainCharacter`:**
    * `Is Aiming` (`Boolean`) — controlado **100% pelo RMB** (`IA_Aim`).
    * `Hold Knife` (`BP_Knife Object Reference`) — guarda a referência da faca atualmente na mão.
  * **Montagens de Animação:**
    * `AM_Aim_TopHalf` (reproduzida com `In Play Rate = 0.5` ao entrar em mira).
    * `AM_Throw_TopHalf` (reproduzida com `In Play Rate = 1.0` ao lançar).
  * **Socket de fixação:** `HandGrip_R` no componente `Mesh` do `BP_MainCharacter`.

---

## 2. Regras de Design (Decisões Fechadas)
1. **Desacoplamento Aim vs. Throw:**
   * O estado `Is Aiming` é controlado exclusivamente pelo botão direito (**RMB**).
   * Atirar (**LMB**) **não** desliga `Is Aiming` — se o jogador continuar a segurar o RMB depois de atirar, o personagem permanece em estado de mira.
2. **Prevenção de referências nulas (`None`):**
   * `Destroy Actor` não limpa automaticamente a variável `Hold Knife` no mesmo frame (fica *pending kill*). Por isso, faz-se sempre `SET Hold Knife` (vazio / `None`) logo após destruir ou lançar a faca.
3. **Trajetória Visual (requisito futuro):**
   * A visibilidade do arco da faca tem de ser controlada por uma variável booleana (para poder ligar/desligar facilmente).
   * A cor da trajetória deve indicar de antemão se o destino do teleporte é válido ou inválido (evitando atirar facas para locais que não teleportam).

---

## 3. Arquitetura Atual (Bloco 1 — Concluído e Validado em PIE)

### Fluxo `IA_Aim` (RMB) no `BP_MainCharacter`
* **`Started` (pressionar RMB):**
  1. `Play Anim Montage` (`AM_Aim_TopHalf`, `In Play Rate = 0.5`, `Target = self`)
  2. `SpawnActor BP_Knife` (`Spawn Transform` = `Mesh` -> `Get Socket Transform` de `HandGrip_R`, `Transform Space = RTS World`, `Collision Handling Override = Default`, `Transform Scale Method = Multiply Scale With Root Component Scale`)
  3. `Set Owner` (`Target` = faca spawnada, `New Owner` = `self`)
  4. `SET Hold Knife` (guarda o `Return Value` do `SpawnActor`)
  5. `Set Collision Enabled` (`Target` = `throwing_knife` da faca, `New Type = No Collision`)
  6. `Attach Actor To Component` (`Target` = `Hold Knife`, `Parent` = `Mesh`, `Socket Name = HandGrip_R`, `Location Rule = Snap to Target`, `Rotation Rule = Snap to Target`, `Scale Rule = Keep Relative`, `Weld Simulated Bodies = True`)
  7. `SET Is Aiming = true`
* **`Canceled` / `Completed` (soltar RMB):**
  1. `SET Is Aiming = false`
  2. Macro **`? Is Valid`** (`Utilities`, com ícone de interrogação branco — *não* a função pura `f Is Valid`) a validar `GET Hold Knife`:
     * Saída **`Is Valid`**: `Destroy Actor` (`Target = Hold Knife`) -> `SET Hold Knife` (vazio / `None`) -> `Stop Anim Montage` (`Target = self`, `Anim Montage = AM_Aim_TopHalf`)
     * Saída **`Is Not Valid`**: `SET Hold Knife` (vazio / `None`) -> `Stop Anim Montage` (`Target = self`, `Anim Montage = AM_Aim_TopHalf`)

### Fluxo `IA_Throw` (LMB) no `BP_MainCharacter`
* **`Started` (clicar LMB):**
  1. `Branch` com condição **`AND` (Boolean)** entre:
     * `GET Is Aiming`
     * Função pura `f Is Valid` (`Utilities`) aplicada a `GET Hold Knife`
  2. Saída **`True`**:
     1. `Play Anim Montage` (`AM_Throw_TopHalf`, `In Play Rate = 1.0`, `Target = self`)
     2. `Detach From Actor` (`Target = Hold Knife`, todas as regras em `Keep World`)
     3. `Set Simulate Physics` (`Target = throwing_knife`, `Simulate = True`)
     4. `Set Collision Enabled` (`Target = throwing_knife`, `New Type = Collision Enabled (Query and Physics)`)
     5. `Add Impulse` (`Target = throwing_knife`, `Vel Change = True`) com vetor calculado a partir de:
        * `Follow Camera` -> `Get Forward Vector` -> `Rotate Vector Around Axis` (`Angle Deg = 10.0`, `Axis = (0, 0, 1)`) -> multiplicado por `Throw Force` -> `Break Vector` ligado a `Impulse X / Y / Z`.
        * *(Nota: no grafo existem também nós não ligados ou alternativos de `Get Player Camera Manager -> Get Camera Rotation -> Get Forward Vector` que podem ser limpos no Bloco 6).*
     6. `Set Actor Rotation` (`Target = self`, `New Rotation = Get Control Rotation`, `Teleport Physics = False`)
     7. Limpeza de `Hold Knife` (`SET Hold Knife` = vazio) **sem** alterar `Is Aiming`.

### Armadilhas / Erros Já Resolvidos (Não Repetir)
* **Usar `f Is Valid` em vez de `? Is Valid` no `IA_Aim`:** a função pura não ramifica o fluxo de execução; para `Destroy Actor` é obrigatória a macro `? Is Valid` em `Utilities`.
* **`Destroy Actor` com `Target = self`:** confirmar sempre que o pino `Target` está ligado a `GET Hold Knife` e nunca a `self`.
* **Pose presa ao largar o RMB sem atirar:** resolvido ao adicionar `Stop Anim Montage (AM_Aim_TopHalf)` no fim do ramo `Canceled`/`Completed` do `IA_Aim`.

---

## 4. Plano de Execução (Blocos Seguintes)

### Bloco 2: `BP_Knife` — Orientação e Física
* Abrir `BP_Knife` -> **Viewport** -> selecionar `throwing_knife`.
* Garantir que a ponta/lâmina está alinhada com o eixo **`+X`** (frente local do ator), ajustando apenas a rotação local do mesh se necessário.
* Confirmar que `throwing_knife` tem **`Generate Hit Events`** ativo nos detalhes de colisão para disparar `OnComponentHit` / `Event Hit`.
* Compilar e guardar (`Ctrl + S`).

### Bloco 3: Teleporte & Gravidade (`CanBlinkToLocation`)
* Implementar/rever a lógica de impacto no `BP_Knife` para disparar o teleporte do `BP_MainCharacter` (usando `Owner` ou referência válida).
* Criar ou validar a função **`CanBlinkToLocation`**:
  * Suportar gravidade e diferentes normais de superfície (chão, paredes, cantos).
  * Impedir que o personagem fique preso dentro da geometria ao teleportar.
  * Fornecer um retorno booleano claro (`True` = destino válido, `False` = inválido) para poder ser reutilizado na trajetória visual.

### Bloco 4: Trajetória Visual & Cor por Validade
* Adicionar uma variável booleana (ex.: `Show Trajectory`) para controlar a visibilidade do arco de mira.
* Calcular o arco enquanto `Is Aiming == true` usando **`Predict Projectile Path`** (alinhado com a mesma direção, ângulo e `Throw Force` usados no `Add Impulse`).
* Avaliar o ponto de impacto previsto com **`CanBlinkToLocation`**:
  * Alterar a cor do indicador visual (ex.: verde/ciano quando válido, vermelho quando inválido).

### Bloco 5: Pose de Mira / Alinhamento (`AM_Aim_TopHalf`)
* **Problema atual:** na pose de mira, o braço esquerdo fica aberto para o lado (tipo T-pose/equilíbrio) e o braço direito levantado de lado, fazendo parecer que o personagem aponta para a esquerda em vez de para a frente da câmara.
* **Ação:** ajustar a animação `AM_Aim_TopHalf` (rotação/offset do torso ou braços, ou substituição por um *Aim Offset* / pose frontal) para alinhar visualmente a mira com a frente da câmara.

### Bloco 6: Testes Finais, Limpeza & Fecho
* Validar em **PIE** todos os cenários:
  * Segurar RMB -> entra em mira, pose correta, trajetória visível (se ativa) e muda de cor entre destino válido/inválido.
  * Soltar RMB sem atirar -> faca destruída, `Hold Knife = None`, pose e trajetória desaparecem.
  * Segurar RMB + clicar LMB -> faca voa alinhada com a ponta, teleporta em destinos válidos, não teleporta em inválidos e personagem mantém `Is Aiming = true` enquanto o RMB não for largado.
  * Clicar LMB duas vezes seguidas sem soltar RMB -> sem erros de *Accessed None* no Output Log.
* Limpar nós soltos/não usados no `EventGraph` do `BP_MainCharacter`.
* Fazer commit na branch **`fix/blink-aim-throw`**.

---

## 5. Checklist de Retoma num Novo Chat
1. Confirmar que o projeto está na branch **`fix/blink-aim-throw`** e que `BP_MainCharacter` compila sem erros.
2. Carregar este ficheiro (`UR_Blink_Project_Handoff.md`) como contexto inicial.
3. Arrancar diretamente pelo **Bloco 2 (`BP_Knife`)** e partilhar prints do **Viewport** e do **EventGraph** do `BP_Knife`.