---
title: WeaponData
parent: API Reference
nav_order: 22.3
---
# WeaponData

`ReplicatedStorage.Modules.Combat.WeaponData`. Weapon definitions (type, sell price, animations).

| Function | Returns | What it does |
|---|---|---|
| `Get(weaponName)` | table | The weapon's data (cached). |
| `GetTypeName(weaponName)` | string? | Its type (Dagger, Sword, Fist, Spear, Mage). |
| `GetBlockReactNames(weaponName)` | `{Left, Right}?` | Animation names for block reactions. |
| `GetMovementAnimation(weaponName, kind)` | Animation? | The idle / walk / run animation for the weapon. |
