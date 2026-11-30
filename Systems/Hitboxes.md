---
title: Hitboxes
parent: Systems
nav_order: 11
tags: [shinseina, system, combat]
---
# Hitboxes

`ReplicatedStorage.Modules.Combat.HitboxModule` (1159) + `GoodSignal`, `Types`, `HitboxDebug`.
Lag-compensated through **chrono** (`Modules.Replication.chrono`, set up by `ServerScriptService.Scripts.ChronoSetup`). chrono keeps its own remotes (the only non-ByteNet remotes left).

Used by melee skills (Punch, HeavyPunch, Weapon, HeavySwing, Carry...). See [Skill Index](../Indexes/Skill%20Index.html).
Related: [Damage and Healing](../Systems/Damage%20and%20Healing.html) · [Projectiles](../Systems/Projectiles.html) · [ByteNet Networking](../Systems/ByteNet%20Networking.html)
