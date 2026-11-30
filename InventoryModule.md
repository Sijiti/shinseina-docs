---
title: InventoryModule
parent: API Reference
nav_order: 13
---
# InventoryModule

`ServerScriptService.Modules.InventoryModule`. Abilities (spells and skills) and the weapon the player owns.

| Function | What it does |
|---|---|
| `GiveAbility(character, abilityName, category)` | Gives a spell or skill and saves it to `profile.Data.Inventory[name] = category`. `category` is `"Spell"` or `"Skill"`. |
| `GiveWeapon(player, weaponName)` | Gives the weapon tool and saves it as `profile.Data.Weapon`. |
| `RemoveWeapon(player)` | Removes the weapon tools, the back model and the weapon M2 ability, and sets `Data.Weapon` to an empty string. |
| `Restore(player, character, profile)` | Gives back every saved ability on spawn. |