# UR_Blink_Project — Handoff Técnico & Plano de Execução

## 1. Contexto do Projeto & Ambiente
* **Projeto:** UR_Blink_Project (protótipo indie em **Unreal Engine 5.8**, mecânica principal de lançar uma faca/kunai e teleportar/blink para o local de impacto).
* **Caminho local:** `E:\Unreal\Projetos\UR_Blink_Project 5.8 5.8\`
* **Repositório / Git:** GitHub (`carnide`), branch ativa **`fix/blink-aim-throw`** (criada a partir de `ai-cleanup-baseline`).
* **Assets e Componentes Principais:**
  * `BP_MainCharacter` — gere o estado de mira, o ciclo de vida da faca na mão, as montagens de animação e o preview de trajetória.
  * `BP_Knife` — ator de projétil contendo o mesh `throwing_knife` (física, colisão e lógica de impacto/blink) e o componente filho `Shine` (brilho geral à volta da faca).
  * `IMC_Default` — *Input Mapping Context* com `IA_Aim` (RMB) e `IA_Throw` (LMB), ambos **sem triggers extra**.
  * `M_BlinkPreview` & `MI_BlinkPreview` — material base *Unlit / Translucent* com parâmetro vetorial **`TintColor`** (verde padrão `R=0.043, G=0.47, B=0.0, A=0.65`; vermelho `R=1.0, G=0.0, B=0.0, A=0.65`).
  * **Componentes de Preview em `BP_MainCharacter`:**
    * `TrajectorySpline` (`SplineComponent`) — recebe os pontos de `Out Path Positions` (ainda sem renderização visual por malhas).
    * `TargetMarker` (`StaticMeshComponent`, `SM_Cube`, escala `0.1, 0.1, 0.1`) — configurado com `MI_BlinkPreview`, usado atualmente como marcador único de destino.
  * **Variáveis em `BP_MainCharacter`:**
    * `Is Aiming` (`Boolean`) — controlado **100% pelo RMB** (`IA_Aim`).
    * `Hold Knife` (`BP_Knife Object Reference`) — guarda a referência da faca atualmente na mão.
    * `ThrowForce` (`Float`) — força de arremesso da faca.
    * `SafePoint` / `BaseLocation` (`Vector`) — usadas na lógica de validação.
    * *(Temporária — para remover na limpeza)* `KnifePitchOffset` (`Float`), usada com as teclas `Q`/`E`, `Print String` e o custom event `ApplyKnifePitch` para afinar o ângulo da faca em PIE.
  * **Montagens de Animação:**
    * `AM_Aim_TopHalf` (reproduzida com `In Play Rate = 0.5` ao entrar em mira).
    * `AM_Throw_TopHalf` (reproduzida com `In Play Rate = 1.0` ao lançar).
  * **Socket de fixação:** `HandGrip_R` no componente `Mesh` do `BP_MainCharacter`.

---

## 2. Regras de Design (Decisões Fechadas)
1. **Desacoplamento Aim vs. Throw:**
   * O estado `Is Aiming` é controlado exclusivamente pelo botão direito (**RMB**).
   * Atirar (**LMB**) **não** desliga `Is Aiming` — se o jogador continuar a segurar o RMB depois de atirar, o personagem permanece em estado de mira.
2. **Prevenção de referências nulas (`None` / `pending kill`):**
   * `Destroy Actor` não limpa automaticamente a variável `Hold Knife` no mesmo frame (fica *pending kill*). Por isso, faz-se sempre `SET Hold Knife` (vazio / `None`) logo após destruir ou lançar a faca **e** valida-se `Hold Knife` com `? Is Valid` antes de ler a sua posição em `UpdateBlinkTrajectory`.
3. **Separação de Orientação (Mão vs. Voo):**
   * O mesh `throwing_knife` dentro do `BP_Knife` aponta para **`+X`** (`Pitch = -90.0°` local) para manter consistência física e de trajetória em voo.
   * O encaixe visual na mão é aplicado exclusivamente no `BP_MainCharacter` via `Set Actor Relative Rotation` e `Set Actor Relative Location` após o `Attach Actor To Component`.
4. **Trajetória Visual (requisito atualizado):**
   * A mira deve renderizar **uma trajetória de vários cubos ao longo do arco** (tipo jogo de arremesso), e não apenas um único cubo (`TargetMarker`) no destino.
   * A cor da trajetória deve refletir **exatamente** a validação real do `BP_Knife` (`CanBlinkToLocation`), evitando divergências entre o preview e o teleporte efetivo.

---

## 3. Estado Atual & Problemas Conhecidos (Pós-Teste PIE)

### O que já está implementado
* **Bloco 1 (Input, Aim e Throw):** Concluído (`IA_Aim` e `IA_Throw` funcionais).
* **Bloco 2 (`BP_Knife` Orientação, Física e Encaixe):** Concluído.
* **Bloco 3 (`CanBlinkToLocation`):** Criada em `BP_MainCharacter`, porém **dessincronizada / com lógica de validação incorreta** para rampas, paredes e fora da arena.
* **Bloco 4 (Preview de Trajetória):** Parcialmente implementado:
  * `M_BlinkPreview` e `MI_BlinkPreview` criados com parâmetro `TintColor`.
  * `UpdateBlinkTrajectory` implementado com `Predict Projectile Path By TraceChannel` → `Clear Spline Points` → `For Each Loop` (`Add Spline Point`) → `Update Spline` → `Can Blink to Location` → `Branch` → `Set World Location` + `Set Visibility` + `Set Vector Parameter Value on Materials` (`TintColor`).
  * `ClearBlinkTrajectory` criada e funcional.
  * `Event Tick` no `EventGraph` ligado via `Branch (Is Aiming)` para alternar entre `UpdateBlinkTrajectory` e `ClearBlinkTrajectory`.

### Bugs Ativos & Problemas Identificados no Último Teste
1. **Runtime Errors em `UpdateBlinkTrajectory` (`Hold Knife` inválido / *pending kill*):**
   * *Log:* `Attempted to access BP_Knife_C_26 via property Hold Knife, but BP_Knife_C_26 is not valid (pending kill or garbage)` e `Accessed None` no nó `Predict Projectile Path By TraceChannel`.
   * *Causa:* O `Event Tick` continua a chamar `UpdateBlinkTrajectory` quando `Is Aiming == true` mas `Hold Knife` já foi destruída/lançada ou ainda está nula.
2. **Trajetória mostra apenas 1 cubo (`TargetMarker`), sem arco de múltiplos cubos:**
   * *Causa:* A `TrajectorySpline` recebe os pontos via `Add Spline Point`, mas **nenhuma malha está a ser instanciada/posicionada** ao longo dos pontos da spline (falta um *pool* de `StaticMeshComponent`/`InstancedStaticMeshComponent` ou `SplineMeshComponent`).
3. **Divergência entre a cor do preview e o teleporte real:**
   * **Parede / fora da arena aparecem a VERDE**, mas não permitem teleporte.
   * **Rampa aparece a VERMELHO**, mas ao atirar o teleporte executa e o jogador aparece **debaixo do mapa**.
   * *Causas prováveis:*
     * `Predict Projectile Path By TraceChannel` não verifica o `Return Value` (se não acertar em nada / fora da arena, continua a executar com `Break Hit Result` vazio/antigo).
     * `CanBlinkToLocation` está a falhar na deteção de normal/chão/cápsula em rampas e paredes, **e** o `On Component Hit` do `BP_Knife` provavelmente não está a bloquear o `Teleport` quando `IsValid == false` (ou está a usar `Hit.Location` bruto sem o `AdjustedLocation`).
4. **Desfasamento de velocidade / alcance na trajetória:**
   * No `UpdateBlinkTrajectory`, o `Get Forward Vector (FollowCamera)` está multiplicado por `1.0` fixo em vez da variável `ThrowForce` (e sem o mesmo `Rotate Vector Around Axis` de `10.0°` usado no `Add Impulse` do `IA_Throw`).

---

## 4. Plano de Execução Atualizado (Próximos Passos)

### Prioridade 1 — Corrigir Runtime Errors & Sincronizar Física (`UpdateBlinkTrajectory`)
1. **Proteger o acesso a `Hold Knife`:**
   * No início de `UpdateBlinkTrajectory` (ou no `Event Tick`), validar `Is Aiming` **AND** `Is Valid (Hold Knife)`. Se inválido, chamar `ClearBlinkTrajectory` e sair.
2. **Igualar a física do preview à física do arremesso real (`IA_Throw`):**
   * Substituir a multiplicação `1.0` pela variável **`ThrowForce`**.
   * Aplicar o mesmo **`Rotate Vector Around Axis` (`Angle Deg = 10.0`, `Axis = (0, 0, 1)`)** ao `Get Forward Vector (FollowCamera)` antes de multiplicar por `ThrowForce`.
3. **Tratar misses (apontar para fora da arena / céu):**
   * Logo após `Predict Projectile Path By TraceChannel`, adicionar um **`Branch`** no pino **`Return Value`**.
   * Se `False` (não atingiu geometria): esconder/pintar de vermelho e **não** chamar `CanBlinkToLocation` com `Hit Result` vazio.

### Prioridade 2 — Corrigir `CanBlinkToLocation` & Teleporte do `BP_Knife`
1. **Rever `CanBlinkToLocation`:**
   * Validar `HitNormal` (ex. `Normal.Z >= 0.7` ou conforme ângulo máximo de rampa desejado) para distinguir chão/rampa caminhável de parede vertical.
   * Elevar o ponto candidato ao longo de `+Z` (metade da altura da cápsula do `BP_MainCharacter` + margem) e empurrar ligeiramente para fora ao longo de `HitNormal` para evitar que a cápsula nasça dentro da rampa ou caia debaixo do mapa.
   * Validar espaço livre final com `CapsuleTrace` / `OverlapCapsule`.
2. **Garantir que `BP_Knife` obedece à mesma função:**
   * No `On Component Hit` do `BP_Knife`, chamar `CanBlinkToLocation` no `Owner` e só executar **`Teleport`** (com **`AdjustedLocation`**, nunca `Hit.Location` direto) se **`IsValid == true`**.

### Prioridade 3 — Renderizar o Arco de Múltiplos Cubos
1. Substituir o cubo único por um conjunto de cubos ao longo da trajetória (ex.: usando um **`InstancedStaticMeshComponent`** com `SM_Cube` + `MI_BlinkPreview`, ou criando/atualizando uma lista fixa de `StaticMeshComponent`s).
2. No `UpdateBlinkTrajectory`, limpar as instâncias anteriores e adicionar/posicionar uma instância para cada ponto (ou a cada `N` pontos) de `Out Path Positions`, aplicando a cor **`TintColor`** verde (`0.043, 0.47, 0.0`) se `IsValid == true` ou vermelha (`1.0, 0.0, 0.0`) se `false`.
3. No `ClearBlinkTrajectory`, limpar também todas as instâncias / esconder todos os cubos do arco.

### Prioridade 4 — Pose de Mira (`AM_Aim_TopHalf`)
* Ajustar a animação `AM_Aim_TopHalf` (ou aplicar *Aim Offset*) para alinhar visualmente os braços/tronco com a frente da câmara.

### Prioridade 5 — Limpeza & Fecho
* Remover variáveis e nós de teste temporários (`KnifePitchOffset`, teclas `Q`/`E`, `Print String`, `ApplyKnifePitch`).
* Validar em **PIE**: chão plano, rampa (não cair debaixo do mapa), parede (vermelho e sem teleporte), fora da arena (vermelho/oculto e sem teleporte), múltiplos disparos sem `Accessed None` no *Message Log*.
* Commit final na branch **`fix/blink-aim-throw`**.

---

## 5. Checklist de Retoma num Novo Chat
1. Confirmar que o projeto está na branch **`fix/blink-aim-throw`**.
2. Carregar este ficheiro (`ur_blink_project_handoff_plano_de_execu_o.md`) como contexto inicial.
3. Arrancar diretamente pela **Prioridade 1 (proteção `Is Valid` de `Hold Knife`, `ThrowForce` + `Rotate Vector Around Axis` e `Branch` no `Return Value` do `Predict Projectile Path`)** e **Prioridade 2 (`CanBlinkToLocation` + `BP_Knife`)**.