---
title: Projectiles
parent: Systems
nav_order: 19
tags: [shinseina, system, combat]
---
# Projectiles

`ReplicatedStorage.Modules.Combat.ProjectileModule` (1214) + `MotionRuntime` (395)
- Server simulates; client visuals in `Assets.Effects.Projectile` (452). See [Effects](../Systems/Effects.html).
- Motions: Linear, Wave, Bezier, Homing. `Sequence` chains them.
- Behaviours: Pierce, Bounce, Stick, Split, `ResetHits`.
- Guaranteed homing doesn't sync.
- Pooling with `Modules.Utilities.PartCache` (template must be anchored).

Used by spells like Ignis, Glacies, Lux. See [Skill Index](../Indexes/Skill%20Index.html).
Related: [Hitboxes](../Systems/Hitboxes.html) · [Damage and Healing](../Systems/Damage%20and%20Healing.html)
