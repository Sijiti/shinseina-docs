---
title: Damage and Healing
parent: Systems
nav_order: 6
tags: [shinseina, system, combat]
---
# Damage and Healing

## DamageModule (481)
`DamageModule.Apply(attacker, target, {Damage, Stun, Ragdoll, Knockback = {MaxForce, Speed, Duration, Direction}, Blockable, Blockbreak, DrainResource, ...})`

## HealModule (36)
- `HealModule.Apply(character, amount)`, `GetMultiplier(character)` = `1 - Antiheal reduction`.
- `ServerScriptService.Scripts.HealthRegen` ticks regen on `workspace.Entities` (TickInterval in Configuration), uses OutfitData.

Related: [Combat Framework](../Systems/Combat%20Framework.html) · [Status Index](../Indexes/Status%20Index.html) (Antiheal, Blockbreak, Stun, Ragdoll) · [Combat Tag](../Systems/Combat%20Tag.html) · [Hitboxes](../Systems/Hitboxes.html)
