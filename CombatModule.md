---
title: CombatModule
parent: API Reference
nav_order: 1
---
# CombatModule

`ReplicatedStorage.Modules.Combat.CombatModule`. The entry point of the combat framework. Everything else (skills, statuses, characters) hangs off it.

| Function | Returns | What it does |
|---|---|---|
| `combat.CreateServer()` | server | Creates the server side of the framework. Call once from the server bootstrap. |
| `combat.CreateClient()` | client | Creates the client side. Call once from `CombatController`. |
| `combat.CreateSkill(name, extendsFrom?)` | skill class | Defines a skill. Put the module in `ReplicatedStorage.Skills.Regular` or `Spells` and it registers itself. `extendsFrom` inherits from another skill. |
| `combat.CreateHoldableSkill(name, extendsFrom?)` | skill class | Same as `CreateSkill`, but the skill stays active while the key is held. |
| `combat.CreateStatusEffect(name, extendsFrom?)` | status class | Defines a status effect. Put it in `Skills.Buffs` or `Skills.Debuffs`. |
| `combat.DefineMessage(method, options)` | nothing | Declares a skill message (client and server talk about a running skill). `Unreliable = true` sends it on the unreliable packet. |

```lua
local combat = require(game.ReplicatedStorage.Modules.Combat.CombatModule)
local Dash = combat.CreateSkill("Dash")
```