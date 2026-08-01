# 🎮 The Outlast Trials — HUD & UI Mod

> **Centralized HUD Mod** para The Outlast Trials — Reorganiza e centraliza a interface do jogador para uma experiência visual mais limpa.

---

## 📦 Conteúdo do Pak

O arquivo `OPP_CentralizedHUD_P.pak` contém **34 arquivos** modificados organizados em 4 módulos principais:

---

### 🩸 1. HUD — Barra de Vida & Inventário Centralizado
**Caminho:** `Content/Widgets/UI/HUD/`

| Arquivo | Descrição |
|---------|-----------|
| `LinearInventory.uasset` / `.uexp` | Widget principal do inventário linear (hotbar). Modificações de alinhamento horizontal para centralizar barras de vida, sanidade, ícones de detecção e texto do item/rig. |
| `PlayerHud.uasset` / `.uexp` | HUD principal do jogador. |

#### Modificações no LinearInventory:
- **Barra de Vida/Sanidade** (`VerticalBoxSlot_3`): `HorizontalAlignment` → `HAlign_Center`
- **Texto do Item/Rig** (`VerticalBoxSlot_1`): `HorizontalAlignment` → `HAlign_Center`
- **Ícones de Detecção — Sol/Lua/Alto-falante** (`VerticalBoxSlot_2`): `HorizontalAlignment` → `HAlign_Center` + `Padding.Left = 93px` (ajuste fino para alinhamento visual perfeito entre as barras de vida)

---

### 🎨 2. UI — Texturas de Menu & Ícones de Classe
**Caminho:** `Content/UI/Menus/Assets/`

| Arquivo | Descrição |
|---------|-----------|
| `base_menu_large_02` (`.png` / `.uasset` / `.uexp`) | Textura de fundo grande do menu (variante 02) |
| `base_menu_large_03` (`.png` / `.uasset` / `.uexp`) | Textura de fundo grande do menu (variante 03) |
| `class_bruiser` (`.png` / `.uasset` / `.uexp`) | Ícone da classe Bruiser |
| `class_mender` (`.png` / `.uasset` / `.uexp`) | Ícone da classe Mender |
| `class_snarler` (`.png` / `.uasset` / `.uexp`) | Ícone da classe Snarler |
| `class_watcher` (`.png` / `.uasset` / `.uexp`) | Ícone da classe Watcher |

---

### 🏠 3. Lobby — Menu Social
**Caminho:** `Content/MapSet/Lobby/Blueprints/`

| Arquivo | Descrição |
|---------|-----------|
| `LobbySocialMenuScene_BP.uasset` / `.uexp` | Blueprint da cena do menu social do lobby |

---

### ⚙️ 4. Sistemas Globais
**Caminho:** `Content/Systems/Global/`

| Arquivo | Descrição |
|---------|-----------|
| `RBGameInstance_BP.uasset` / `.uexp` | Blueprint da instância do jogo (raiz) |
| `Holder/HKSaveGame.uasset` / `.uexp` | Sistema de save game |
| `Holder/RBCodeMinimal.uasset` / `.uexp` | Código base mínimo do jogo |
| `Holder/RBGameInstance_BP.uasset` / `.uexp` | Blueprint da instância do jogo (holder) |
| `Holder/RBGameState_BP.uasset` / `.uexp` | Blueprint do estado do jogo |

---

## 🛠️ Instalação

1. Localize a pasta de mods do The Outlast Trials:
   ```
   [Pasta do Jogo]\TheOutlastTrials\Content\Paks\~mods\
   ```
   > Se a pasta `~mods` não existir, crie-a manualmente.

2. Copie o arquivo `OPP_CentralizedHUD_P.pak` para a pasta `~mods`.

3. Inicie o jogo normalmente.

---

## 🗑️ Desinstalação

Basta remover o arquivo `OPP_CentralizedHUD_P.pak` da pasta `~mods`.

---

## 🔧 Ferramentas Utilizadas

| Ferramenta | Uso |
|------------|-----|
| [UAssetAPI](https://github.com/atenfyr/UAssetAPI) | Leitura e escrita programática de arquivos `.uasset` / `.uexp` (UE4.27) |
| [Repak](https://github.com/trumank/repak) | Empacotamento dos arquivos modificados em `.pak` |
| .NET / C# | Script de automação das modificações binárias |

---

## 📐 Detalhes Técnicos

### Abordagem de Modificação
Todas as modificações são feitas **in-place** nos arquivos `.uasset`, alterando apenas propriedades existentes ou adicionando propriedades compatíveis com a estrutura original do widget. Nenhuma propriedade estrutural nova é injetada para evitar crashes na deserialização do UE4.

### Padrão Seguro de Edição
```
1. Copiar arquivos vanilla (.uasset + .uexp) como base
2. Modificar apenas: HorizontalAlignment (BytePropertyData) e Padding (StructPropertyData/Margin)
3. Nunca injetar SizeRule, Justification ou outras propriedades estruturais inexistentes
4. Sempre sincronizar .uasset e .uexp juntos
5. Reempacotar com repak
```

### Valores de Alinhamento Finais
| Elemento | HorizontalAlignment | Padding.Left |
|----------|---------------------|--------------|
| Barra de Vida/Sanidade | `HAlign_Center` | `0` |
| Texto do Item/Rig | `HAlign_Center` | `0` |
| Ícones de Detecção | `HAlign_Center` | `93px` |

---

## ⚠️ Compatibilidade

- **Engine:** Unreal Engine 4.27
- **Jogo:** The Outlast Trials
- **Versão:** Compatível com a versão atual do jogo (sujeito a quebrar com updates que modifiquem os widgets do HUD)

---

## 📝 Notas

- O padding de `93px` nos ícones de detecção é necessário porque o `HorizontalBox_2` que contém os ícones (Sol, Lua, Alto-falante) não é internamente simétrico. O ajuste compensa essa assimetria visual.
- Modificações nos arquivos `.uasset` devem ser feitas com extremo cuidado — a engine é muito sensível a alterações na estrutura binária e pode crashar se propriedades incompatíveis forem injetadas.

---

**Feito com 💀 e muita paciência pixel-a-pixel.**
