---
title: Inventory
parent: Systems
nav_order: 14
tags: [shinseina, system, data]
---
# Inventory

`ServerScriptService.Modules.InventoryModule` (107)
- `GiveAbility(character, name, "Spell"|"Skill")` → `profile.Data.Inventory[name] = category`.
- `GiveWeapon` / `RemoveWeapon(player)` (tools, back model, M2 ability, `Data.Weapon = ""`).

## Hotbar
`StarterGui.MainGui.BackpackClient` (751). Categories: Weapon, Skill, Spell, Scroll, Trinket, Ingredient, Other.
`BackpackPackets` (`requestSlots`, `slots`, `updateSlots` as `map<string,string>`). Saves only names the player owns; skipped if no slot reply came. Server side: `SlotDataHandler`.

Related: [Weapons](../Systems/Weapons.html) · [Economy](../Systems/Economy.html) · [Profiles and Data](../Systems/Profiles%20and%20Data.html) · [HUD](../Systems/HUD.html)
