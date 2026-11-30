---
title: Weapons
parent: Systems
nav_order: 24
tags: [shinseina, system, combat]
---
# Weapons

`ReplicatedStorage.Modules.Combat.WeaponData` (332): `Get`, `GetBlockReactNames`, `GetMovementAnimation`, `GetTypeName`.

## Types
Axe, Dagger, Sword (per type: MaxCombo, ComboResetTime, Cooldown, HitboxSize/Offset, Movement anims, BlockAnimation). Hit defaults: Windup 0.29, HitboxTime 0.1, Stun 0.35.

## Weapons
| Weapon | Type |
|---|---|
| Iron Dagger | Dagger |
| Black Sword | Sword |
| Orcish Sword | Sword |
| Ice Axe | Axe |

- Skills: `Weapon` (M1 combo), `HeavySwing`, `BlackSwordCritical`. `WeaponTrail` module + effect.
- Given/removed via `InventoryModule.GiveWeapon` / `RemoveWeapon`. See [Inventory](../Systems/Inventory.html).
- Bought/sold with trade-in at the Blacksmith. See [Economy](../Systems/Economy.html).
- Animations on `Workspace.WeaponRig`.
