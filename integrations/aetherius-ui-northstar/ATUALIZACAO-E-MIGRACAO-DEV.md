# Guia de Atualização e Integração Incremental — AETHERIUS RODA DE ANIMAÇÕES (Carregar Caixa)

> **Público-alvo:** Desenvolvedor responsável pela integração no servidor oficial (`aetherius-client` / `AetheriusUI_Northstar` / SkyMP + modpack oficial).  
> **Base de comparação:** versão em produção na `AETHERIUS - INTEGRACAO 0.53` / `AETHERIUS - NORTHSTAR UI` (commit `f6193e4` neste repositório).  
> **Novidade entregue neste update:** Gesto **"Carregar caixa"** na categoria **Atividades** (tecla `K`), com **sorteio aleatório (50/50)** entre **2 variantes calibradas in-game** (Diagonal no peito e Horizontal com as duas mãos), **caminhada livre com `WASD`** enquanto carrega a caixa e **sincronização multiplayer completa** para jogadores remotos.

---

## 1. Resumo Executivo: O que muda no Cliente vs. Servidor Oficial

| Camada | Precisa atualizar? | Risco de sobrescrever / voltar updates do servidor oficial? |
|---|---|---|
| **Backend / Servidor (`aetherius-server`)** | **Não exige alteração.** Zero *breaking changes* — o SkyMP já replica eventos de animação (`UpdateAnimation`) automaticamente. | **Nenhum.** Não toque no backend. |
| **Plugins / ESPs (`loadorder` / `plugins.txt`)** | **Não precisa de ESP.** Usa o registro vanilla `ANIO 00103652` (`AnimObjectMQ201DrinkPlatter`) via arquivo solto. | **Nenhum.** Zero slot de plugin, zero conflito com NPCs lenhadores/cozinheiros. |
| **Pandora / Nemesis (`Behaviors/`)** | **Não precisa rodar Pandora/Nemesis.** Usa o estado vanilla `OffsetCarryMQ201DrinkTray` já presente no `mt_behavior.hkx` + submod OAR. | **Nenhum.** |
| **Modpack Cliente — Meshes/Animações (`Data/meshes/`)** | **Sim (obrigatório).** 5 arquivos novos/override em `Data/meshes/` (NIF da caixa + 2 HKX vanilla + 2 JSON do OAR). | **Nenhum**, desde que tenha prioridade acima de `Rudy HQ - Miscellaneous SE` (que tem um `animobjectmq201drinkplatter.nif`). |
| **Frontend da Roda (`client/ui-core/frontend/emotes/`)** | **Sim (obrigatório).** 2 arquivos alterados (`emotes.js` e `emote-art.js`); `emotes.css` não mudou. | **Nenhum.** Apenas 1 entrada adicionada em `Atividades` e 1 ícone SVG `crate`. |
| **Código-fonte do Cliente (`aetherius-client`)** | **Sim (obrigatório, patch cirúrgico).** Alterações pontuais em apenas 2 arquivos TypeScript: `emoteControl.ts` e `sync/animation.ts`. | **Nenhum**, desde que você aplique **apenas os diffs da Seção 4** no seu repositório oficial e **NÃO** copie um `skymp5-client.js` compilado antigo por cima. |

> **Regra de ouro para não voltar updates do oficial:** este repositório **não distribui** `skymp5-client.js` compilado. Integre os 5 arquivos de `Data/meshes/`, os 2 arquivos de `frontend/emotes/` e aplique o patch cirúrgico em `emoteControl.ts` e `sync/animation.ts` na sua branch oficial do `aetherius-client`, rodando o build oficial normalmente.

---

## 2. Lista Exata dos Arquivos do Pacote

Todos os arquivos prontos para distribuição estão dentro de `integrations/aetherius-ui-northstar/`:

### 2.1. Assets do Modpack Cliente (`integrations/aetherius-ui-northstar/Data/`) — **5 arquivos**

| Status | Caminho destino no Modpack (`Data/`) | Tamanho | SHA-256 | Função |
|---|---|---|---|---|
| **Override** | `meshes/AnimObjects/AnimObjectMQ201DrinkPlatter.nif` | `62109` bytes | `B146C4B8CCF640E9D87E1CA54394F0809FB2CE9D7561ABF3D92B7FF2962CCDA3` | NIF duplo sem colisão (`bhkCollisionObject` removido) da caixa East Empire Company (`cratesmall01eeco.nif`), anexado a `NPC R Hand [RHnd]`, com os nós `AetheriusCrateShoulder` e `AetheriusCrateFront`. |
| **Novo** | `meshes/actors/character/animations/MQ201Party_HoldingDrinkTray.hkx` | `9616` bytes | `043DC0EB04AD58F68D6E071F5B3A544EC138A99978169EB2807FE2EB73EE7EC1` | Cópia da animação vanilla `OffsetCarryLog.hkx` (Variante 0 — Diagonal no peito). |
| **Novo** | `meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/config.json` | `191` bytes | `F615D8823B863EBDBC6200354F1A84EFD11A8B4B2A0870A01D853AE9316D6537` | Manifesto raiz do mod OAR `AetheriusCarryCrate`. |
| **Novo** | `meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/Horizontal/config.json` | `397` bytes | `2DA9DFF69884BBC4F12FD3479638C6CBC3AD2244D5F25AB651447186BBA57FB3` | Submod OAR (prioridade `2147482650`, `CompareValues` em `actorValue: 70` / `Variable03 == 1.0`). |
| **Novo** | `meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/Horizontal/MQ201Party_HoldingDrinkTray.hkx` | `7888` bytes | `DFE6DE2F2E2D8F1CF363E5878204CE9C6EC915CD9A7165B965635224959B58D7` | Cópia da animação vanilla `OffsetWoodPosture.hkx` (Variante 1 — Horizontal com as duas mãos). |

> **Ordem no Modpack / MO2:** o arquivo `meshes/AnimObjects/AnimObjectMQ201DrinkPlatter.nif` precisa vencer `Rudy HQ - Miscellaneous SE` (caso presente no modpack).

### 2.2. Frontend da Roda (`integrations/aetherius-ui-northstar/frontend/emotes/`) — **2 arquivos alterados**

| Status | Caminho no `aetherius-client` / Modpack (`Platform/UI/aetheriusui/emotes/`) | Tamanho | SHA-256 | O que mudou |
|---|---|---|---|---|
| **Modificado** | `emotes.js` | `7114` bytes | `FDFEE78242CD33C53682948FDA2EAEFE27C00FEBB8D2BD14AF8AF10E689B8EEC` | Adiciona `['OffsetCarryMQ201DrinkTray', 'Carregar caixa']` como 8º item da categoria `Atividades` (mantendo 8 itens equilibrados na roda, igual a `Reações`, `Posturas` e `Diversão`). |
| **Modificado** | `emote-art.js` | `5424` bytes | `5778A6E4A474FD12C4A6E970F4FF5EF0E197827F124E1F84655EE2BBB8E918FB` | Adiciona o desenho SVG `'crate'` em `drawings` e inclui `'crate'` no índice `7` de `artByGroup[4]` (`Atividades`). |
| *Inalterado* | `emotes.css` | `5434` bytes | `5C6E6D00422830689C7B1A725BB2BEACD63AE3A9D34723C87079B6172147A5BB` | Nenhuma alteração (incluído apenas por completude). |

---

## 3. Arquitetura Técnica e Decisões de Engenharia

### 3.1. Por que `OffsetCarryMQ201DrinkTray` + `AnimObjectMQ201DrinkPlatter`
- No `mt_behavior.hkx` vanilla, `OffsetCarryLogStart`, `OffsetCarryBasketStart` e `OffsetWoodStart` **não** possuem `AnimObjLoad` embutido (sozinhos deixam as mãos vazias).
- `OffsetFlowerBasketStart` já pertence ao `SkyInventory` (mochila), e `OffsetCarryPotStart` carrega dois objetos (`AnimObjectCastIronPotSmall` + `AnimObjectWoodenLadle` usado por NPCs cozinhando).
- **`OffsetCarryMQ201DrinkTray`** aciona simultaneamente `LeftOffsetMQ201PartyHoldingDrinkTray` e `RightOffsetMQ201PartyHoldingDrinkTray` (offset de tronco/braços com caminhada livre), ativa `BSIsActiveModifierIsCarryItem`, carrega **um único** AnimObject (`AnimObjectMQ201DrinkPlatter`, `00103652`, com `BNAM = AnimObjectUnequip`) e toca `Animations\MQ201Party_HoldingDrinkTray.hkx` — nunca usado no RP multiplayer fora da quest vanilla MQ201.

### 3.2. Variante 1 vs. Variante 2 (OAR + `Variable03` + NIF Duplo)
- **ActorValue escolhido:** `Variable03` (**`actorValue: 70`** no `RE::ActorValue`, confirmado via `espm.pdb` / `dodgeDiagonal.ts`).
  - `Variable04` (`71`) já é usada pela esquiva diagonal (`dodgeDiagonal.ts`).
  - `Variable05..10` (`72..77`) já têm dono no projeto (olhar / ragdoll do SkyMP).
  - `Variable03` (`70`) está **100% livre** tanto no `aetherius-client` quanto em todos os configs OAR do modpack.
- **Prioridade OAR:** `2147482650` (abaixo de `SkyRobbery` `2147482900` e `SkyInventory` `2147482800`, única para `MQ201Party_HoldingDrinkTray.hkx`).
- **NIF duplo (26 blocos, 62 KB, sem colisão):**
  - Raiz `BSFadeNode` (`Prn = "NPC R Hand [RHnd]"`) com 2 nós irmãos de visibilidade alternados apenas via `NetImmerse.setNodeScale` (chamada escalar pura, sem `FloatArray` que o `CallNative.cpp` do SkyrimPlatform rejeita):
    1. **`AetheriusCrateShoulder`** (escala padrão `1.0`) → filho **`AetheriusCrateShoulderFit`**:
       - Pose: `OffsetCarryLog.hkx` (`Variable03 = 0`)
       - Calibrado in-game: `T = [-0.5, -22.1, 12.7]`, `S = 0.48`, `tilt = 0°`, `roll = -18°`
    2. **`AetheriusCrateFront`** (escala padrão `0.0001`, invisível) → filho **`AetheriusCrateFrontFit`**:
       - Pose: `OffsetWoodPosture.hkx` via OAR (`Variable03 = 1`)
       - Calibrado in-game: `T = [-3.91, -21.92, 10.34]`, `S = 0.52`, `tilt = 0°`, `roll = 0°`

### 3.3. Sincronização Multiplayer (Sem Pacote Novo no Servidor)
- No cliente local, ao iniciar `OffsetCarryMQ201DrinkTray`, `EmoteControl` sorteia `variant = Math.random() < 0.5 ? 0 : 1`, grava em `player.setActorValue("Variable03", variant)` e em `sp.storage["aetheriusCarryCrateVariant"] = variant`.
- Em `sync/animation.ts` (`AnimationSource.onSendAnimationEvent`):
  - Se `variant === 0`, transmite `"OffsetCarryMQ201DrinkTray"` normalmente.
  - Se `variant === 1`, reescreve o nome transmitido pela rede para `"AetheriusCarryCrateHoriz"` (mesmo padrão usado pelo SkyMP para `"SkympFakeUnequip"`).
- No cliente remoto (`applyAnimationEvent`):
  - Ao receber `"OffsetCarryMQ201DrinkTray"` ou `"AetheriusCarryCrateHoriz"`, define `Variable03 = 0` ou `1` na réplica, dispara `Debug.sendAnimationEvent(refr, "OffsetCarryMQ201DrinkTray")` e aplica `NetImmerse.setNodeScale` nos nós `AetheriusCrateShoulder` / `AetheriusCrateFront` (com retry curto até o 3D do AnimObject anexar).
  - Ao parar, o cliente local envia `AnimObjectUnequip` seguido de `OffsetStop`. Como o SkyMP converte `AnimObjectUnequip` em `SkympFakeUnequip` na rede (que não descarrega AnimObject), o cliente remoto intercepta `"OffsetStop"`, reseta `Variable03 = 0` e executa `Debug.sendAnimationEvent(refr, "AnimObjectUnequip")`, garantindo que a caixa nunca fique presa na mão de outro jogador.

---

## 4. Patches Exatos no Código-Fonte do `aetherius-client`

Aplique estes dois patches cirúrgicos no seu repositório oficial do `aetherius-client` e recompile `skymp5-client.js` pelo pipeline normal.

### 4.1. `client/src/services/services/emoteControl.ts`

1. **Adicionar `NetImmerse` no tipo `EmotePlatform` (se tipado estritamente):**
```ts
type EmotePlatform = Pick<typeof Platform, "Game" | "Ui" | "Input" | "Debug" | "Utility" | "storage" | "hooks" | "printConsole"> & {
  NetImmerse?: typeof Platform.NetImmerse;
};
```

2. **Constantes e whitelist (`EMOTE_IDS`):**
```ts
const MOVEMENT_CONTROLS = ["Forward", "Back", "Strafe Left", "Strafe Right", "Jump", "Ready Weapon"];
const CARRY_STOP_CONTROLS = ["Jump", "Ready Weapon"];
const CARRY_EMOTES: ReadonlySet<string> = new Set(["OffsetCarryMQ201DrinkTray"]);
const CARRY_VARIANT_AV = "Variable03";
const CARRY_VARIANT_KEY = "aetheriusCarryCrateVariant";
```
Em `EMOTE_IDS`, incluir `"OffsetCarryMQ201DrinkTray"` na linha de `Atividades`:
```ts
  "IdleDrink", "IdleEatingStandingStart", "IdleLooseSweepingStart", "IdleHoe", "IdleRitualStart", "IdleNoteRead", "IdleBook_PageTurn", "OffsetCarryMQ201DrinkTray",
```

3. **Campos privados e helper na classe `EmoteControl`:**
```ts
  private carryExit = false;
  private carryVariant = 0;
  private carryNodeSyncUntil = 0;
```
Em `reset()`:
```ts
  reset(): void {
    this.pending = null;
    this.active = null;
    this.carryExit = false;
    this.carryVariant = 0;
    this.carryNodeSyncUntil = 0;
    this.sp.storage[CARRY_VARIANT_KEY] = 0;
    this.recent.clear();
  }

  private applyCarryCrateNodes(actor: Platform.Actor, variant: number): boolean {
    const ni = this.sp.NetImmerse;
    if (!ni || typeof ni.hasNode !== "function" || typeof ni.setNodeScale !== "function") return false;
    let applied = false;
    try {
      if (ni.hasNode(actor, "AetheriusCrateShoulder", false)) {
        ni.setNodeScale(actor, "AetheriusCrateShoulder", variant === 1 ? 0.0001 : 1, false);
        applied = true;
      }
      if (ni.hasNode(actor, "AetheriusCrateFront", false)) {
        ni.setNodeScale(actor, "AetheriusCrateFront", variant === 1 ? 1 : 0.0001, false);
        applied = true;
      }
    } catch { /* 3D ainda carregando */ }
    return applied;
  }
```

4. **Em `stop(graceful = false)`:**
```ts
    const isCarry = CARRY_EMOTES.has(previous);
    this.carryExit = isCarry;
    let seatedEvent: string | undefined;
    if (isCarry) {
      this.seatedExit = false;
      this.carryNodeSyncUntil = 0;
      this.sp.storage[CARRY_VARIANT_KEY] = 0;
      try { player.setActorValue(CARRY_VARIANT_AV, 0); } catch { /* noop */ }
      this.sendEvent("AnimObjectUnequip");
      this.sendEvent("OffsetStop");
    } else {
      seatedEvent = SEATED_EXIT[previous];
      this.seatedExit = !!seatedEvent;
      this.sendEvent(seatedEvent || "IdleStop");
    }
    const now = Date.now();
    this.stopAt = now;
    this.forceDefaultAt = now + (isCarry ? STOP_CUT_MS : seatedEvent ? SEATED_EXIT_MS : graceful ? STOP_GRACE_MS : STOP_CUT_MS);
```

5. **Em `finishStop()` (logo após ler `phase`, antes de `if (this.seatedExit)`):**
```ts
    if (!player || player.isDead()) { this.forceDefaultAt = 0; this.carryExit = false; return; }
    ...
    if (this.carryExit) {
      const carryUnsafe = phase === "DOWNED" || phase === "GHOST" || player.isInCombat() || player.isOnMount() || player.isWeaponDrawn();
      if (carryUnsafe) { this.forceDefaultAt = 0; this.carryExit = false; this.exitDoneAt = now; return; }
      const carryGone = now - this.stopAt >= 200 && !player.getAnimationVariableBool("bAnimObjectLoaded");
      if (!carryGone && now < this.forceDefaultAt) return;
      this.forceDefaultAt = 0;
      this.carryExit = false;
      this.exitDoneAt = now;
      if (!carryGone && !this.active) {
        this.sendEvent("AnimObjectUnequip");
        this.sendEvent("OffsetStop");
      }
      return;
    }
```

6. **Em `update()` (liberar caminhada com `WASD` e cancelar apenas em pulo, sacar arma, combate, água, montaria, móvel, inventário ou rendição):**
```ts
    const isCarryActive = !!this.active && CARRY_EMOTES.has(this.active);
    const moveControls = isCarryActive ? CARRY_STOP_CONTROLS : MOVEMENT_CONTROLS;
    const moving = moveControls.some(control => {
      const key = this.sp.Input.getMappedKey(control, 0);
      return Number.isInteger(key) && key > 0 && key < 255 && this.sp.Input.isKeyPressed(key);
    });
    if (moving && !this.movementDown && !this.focused && this.active && !(this.sp.storage.aetheriusUiFocused === true)) this.stop();
    this.movementDown = moving;

    if (this.active) {
      const phase = (this.sp.storage["skyDeathInputState"] as { phase?: string } | undefined)?.phase;
      const player = this.sp.Game.getPlayer();
      if (!player || player.isDead() || phase === "DOWNED" || phase === "GHOST") {
        if (player && CARRY_EMOTES.has(this.active)) {
          this.sp.storage[CARRY_VARIANT_KEY] = 0;
          try { player.setActorValue(CARRY_VARIANT_AV, 0); } catch { /* noop */ }
          this.sendEvent("AnimObjectUnequip");
          this.sendEvent("OffsetStop");
        }
        this.active = null;
      } else if (
        player.isInCombat() ||
        (CARRY_EMOTES.has(this.active) && (
          player.isWeaponDrawn() ||
          player.isSwimming() ||
          player.isOnMount() ||
          player.getSitState() !== 0 ||
          this.sp.storage["skyRobberyHandsUp"] === true ||
          this.sp.storage.aetheriusInventoryOpen === true
        ))
      ) {
        this.stop();
      } else if (CARRY_EMOTES.has(this.active) && this.carryNodeSyncUntil && Date.now() <= this.carryNodeSyncUntil) {
        this.applyCarryCrateNodes(player, this.carryVariant);
      }
    }
```

7. **Em `startPending()` (logo antes de `this.sp.Game.forceThirdPerson()`):**
```ts
    if (CARRY_EMOTES.has(pending.id)) {
      const variant = Math.random() < 0.5 ? 0 : 1;
      this.carryVariant = variant;
      this.carryNodeSyncUntil = now + 2000;
      this.sp.storage[CARRY_VARIANT_KEY] = variant;
      try { player.setActorValue(CARRY_VARIANT_AV, variant); } catch { /* noop */ }
    }
    this.sp.Game.forceThirdPerson();
    this.sendEvent(pending.id);
    this.active = pending.id;
```

---

### 4.2. `client/src/sync/animation.ts`

1. **Em `AnimationSource.onSendAnimationEvent` (logo após `if (ignoredAnims.has(animEventName)) return;`):**
```ts
    if (animEventName === "OffsetCarryMQ201DrinkTray" && storage["aetheriusCarryCrateVariant"] === 1) {
      animEventName = "AetheriusCarryCrateHoriz";
    }
```

2. **Em `applyAnimationEvent` (logo antes de `Debug.sendAnimationEvent(refr, anim.animEventName);`):**
```ts
  if (anim.animEventName === "AetheriusCarryCrateHoriz" || anim.animEventName === "OffsetCarryMQ201DrinkTray") {
    const crateVar = anim.animEventName === "AetheriusCarryCrateHoriz" ? 1 : 0;
    if (ac) {
      try { ac.setActorValue("Variable03", crateVar); } catch { /* noop */ }
    }
    Debug.sendAnimationEvent(refr, "OffsetCarryMQ201DrinkTray");
    const crateRefrId = refr.getFormID();
    const applyRemoteCrate = (triesLeft: number): void => {
      Utility.wait(0.1).then(() => {
        const ra = Actor.from(Game.getFormEx(crateRefrId));
        const ni = (Platform as unknown as { NetImmerse?: typeof Platform.NetImmerse }).NetImmerse;
        if (!ra || !ni || typeof ni.hasNode !== "function") return;
        let found = false;
        try {
          if (ni.hasNode(ra, "AetheriusCrateShoulder", false)) {
            ni.setNodeScale(ra, "AetheriusCrateShoulder", crateVar === 1 ? 0.0001 : 1, false);
            found = true;
          }
          if (ni.hasNode(ra, "AetheriusCrateFront", false)) {
            ni.setNodeScale(ra, "AetheriusCrateFront", crateVar === 1 ? 1 : 0.0001, false);
            found = true;
          }
        } catch { /* noop */ }
        if (!found && triesLeft > 1) applyRemoteCrate(triesLeft - 1);
      });
    };
    applyRemoteCrate(10);
    return;
  }
```
*(No import do topo de `animation.ts`, basta importar `NetImmerse` diretamente de `"skyrimPlatform"` e usar `NetImmerse.hasNode` / `NetImmerse.setNodeScale`.)*

3. **Em `applyAnimationEvent` (logo após `Debug.sendAnimationEvent(refr, anim.animEventName);`):**
```ts
  if (anim.animEventName === "OffsetStop") {
    if (ac) {
      try { ac.setActorValue("Variable03", 0); } catch { /* noop */ }
    }
    Debug.sendAnimationEvent(refr, "AnimObjectUnequip");
  }
```

---

## 5. Como Puxar Apenas os Assets no Modpack Oficial (Git)

```bash
# 1. Buscar atualizações sem alterar sua branch atual
git fetch origin

# 2. Puxar apenas os 5 assets do modpack + 2 arquivos do frontend da roda
git checkout origin/main -- \
  integrations/aetherius-ui-northstar/Data/meshes/AnimObjects/AnimObjectMQ201DrinkPlatter.nif \
  integrations/aetherius-ui-northstar/Data/meshes/actors/character/animations/MQ201Party_HoldingDrinkTray.hkx \
  integrations/aetherius-ui-northstar/Data/meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/config.json \
  integrations/aetherius-ui-northstar/Data/meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/Horizontal/config.json \
  integrations/aetherius-ui-northstar/Data/meshes/actors/character/animations/OpenAnimationReplacer/AetheriusCarryCrate/Horizontal/MQ201Party_HoldingDrinkTray.hkx \
  integrations/aetherius-ui-northstar/frontend/emotes/emotes.js \
  integrations/aetherius-ui-northstar/frontend/emotes/emote-art.js
```

---

## 6. Checklist de Validação Pós-Integração (In-Game)

- [ ] **Roda de gestos (`K` → Atividades):** aparece **"Carregar caixa"** com ícone SVG de caixa de madeira sem desalinhar os demais ícones.
- [ ] **Sorteio das 2 variantes:** clicar algumas vezes alterna aleatoriamente entre **Diagonal no peito** (`OffsetCarryLog.hkx`, `T=[-0.5, -22.1, 12.7]`, `S=0.48`, `roll=-18°`) e **Horizontal nas duas mãos** (`OffsetWoodPosture.hkx` via OAR, `T=[-3.91, -21.92, 10.34]`, `S=0.52`), sem clipping.
- [ ] **Caminhada livre:** andar/correr com `WASD` mantém a caixa nas mãos em ambas as variantes.
- [ ] **Saída limpa (local):** clicar no centro da roda, pular (`Espaço`), sacar arma (`R`), entrar em combate, nadar, montar, abrir inventário (`I`) ou levantar as mãos (`B` no SkyRobbery) solta a caixa e devolve os braços ao normal sem travar locomoção.
- [ ] **Outros gestos preservados:** `Acenar` (`IdleWave`) e demais gestos continuam sendo cancelados normalmente ao apertar `WASD`.
- [ ] **Multiplayer (2 jogadores):** Jogador B vê exatamente a mesma variante sorteada pelo Jogador A (Diagonal ou Horizontal) e vê a caixa sumir da mão do Jogador A assim que ele solta (`OffsetStop` → `AnimObjectUnequip`).
- [ ] **Sem conflito com OAR / Esquiva Diagonal / SkyInventory:** abrir o painel do OAR (Detected Problems vazio), testar esquiva diagonal (`Variable04`) e abrir o inventário (`SkyInventory`) com a mochila normalmente.
