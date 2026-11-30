---
title: Targeting and weapons
parent: API Reference
nav_order: 22
---
# Targeting and weapons

## TargetModule

`ReplicatedStorage.Modules.Combat.TargetModule`

| Function | Returns | What it does |
|---|---|---|
| `GetClosest(origin, range, options?)` | `Model?, BasePart?, number?` | Closest valid target within `range` of an instance or position: the model, its part, and the distance. |

## WeaponData

`ReplicatedStorage.Modules.Combat.WeaponData`. Weapon definitions (type, sell price, animations).

| Function | Returns | What it does |
|---|---|---|
| `Get(weaponName)` | table | The weapon's data (cached). |
| `GetTypeName(weaponName)` | string? | Its type (Dagger, Sword, Fist, Spear, Mage). |
| `GetBlockReactNames(weaponName)` | `{Left, Right}?` | Animation names for block reactions. |
| `GetMovementAnimation(weaponName, kind)` | Animation? | The idle / walk / run animation for the weapon. |

## WeaponTrail

`ReplicatedStorage.Modules.Combat.WeaponTrail`. Sends the trail visuals as an effect.

| Function | What it does |
|---|---|
| `Play(character)` / `Stop(character)` | Weapon trail on or off. |
| `PlayPunch(character, start, duration)` / `StopPunch(character)` | Fist trail. |