---
title: ItemService
parent: API Reference
nav_order: 10
---
# ItemService

`ServerScriptService.Modules.ItemService`. Stacking consumable items. Definitions are in `ReplicatedStorage.Modules.Items.ItemData`, tool templates in `Assets.Items`.

| Function | Returns | What it does |
|---|---|---|
| `Count(player, name)` | number | How many of an item the player has. |
| `Has(player, name, amount?)` | boolean | At least `amount` (default 1). |
| `CanGive(player, name, amount?)` | boolean | The item exists, the amount is a whole number and the player has a profile. |
| `Give(player, name, amount?)` | boolean | Adds to the stack. |
| `Take(player, name, amount?)` | boolean | Removes, false if the player has too few. |
| `Restore(player)` | nothing | Rebuilds the tools from saved data (on spawn). |
| `Use(player, name)` | boolean | Uses an item through the handler of its `Use.Type`. The item is taken first and refunded if the use fails. |

Use types: `LearnSpell` (teaches `use.Spell` if the player does not know it).