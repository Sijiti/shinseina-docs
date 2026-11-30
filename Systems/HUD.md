---
title: HUD
parent: Systems
nav_order: 12
tags: [shinseina, system, ui]
---
# HUD

`StarterGui.MainGui`
| Client | Lines | Shows |
|---|---|---|
| BackpackClient | 751 | hotbar (see [Inventory](../Systems/Inventory.html)) |
| HealthClient | 252 | health + temperature colour, Cold/Fire images |
| HudScaler | 118 | scaling |
| ManaClient | 88 | mana |
| ResourceFeedbackClient | 57 | resource feedback |
| LivesClient | 27 | lives |
| NameClient | 23 | name |
| CombatClient | 12 | combat UI |
| CurrencyFrame | - | gold/silver |

Other GUIs: `SpellGui`, `DialogGui` ([Dialog and NPCs](../Systems/Dialog%20and%20NPCs.html)), `PlayerListGui` ([Player List](../Systems/Player%20List.html)), `CustomizationGui`, `PlayGui` ([Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html)), `Commands` ([Command Console](../Systems/Command%20Console.html)).
`Modules.Gui.HudSignals` (`DialogHudHidden`, `Bind(key, signal, cb)`), `DescriptionData`.

## Style
Tool slot fill `164,221,173` (equipped `176,255,192`), UIGradient, UICorner 2, OuterUIStroke 2 px Miter, InnerUIStroke 2 px Bevel at -4, text `9,9,8` Balthazar. See [Conventions](../Conventions.html).
