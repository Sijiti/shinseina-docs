---
title: DamageModule
parent: API Reference
nav_order: 5
---
# DamageModule

`ReplicatedStorage.Modules.Combat.DamageModule`. Server side.

| Function | Returns | What it does |
|---|---|---|
| `Apply(attacker, target, info)` | `DamageContext?` | Runs the whole hit: modifiers, block, parry, knockback, then damage. Returns nil (with a warning) if an argument is missing. |
| `Calculate(attacker, target, info)` | `DamageContext` | Works out the result without applying it. |
| `Knock(targetWrap)` | nothing | Puts the target in Knocked, Stun and Ragdoll for the knock duration. |
| `CreateModifier(name, priority, func)` | nothing | Adds a global modifier. `func(attacker, target, context)` can edit the context, for example cancel the hit. |

`info` fields: `Damage`, `Stun`, `Ragdoll`, `Knockback = {MaxForce, Speed, Duration, Direction}`, `Blockable`, `Blockbreak`, `DrainResource`.

The returned context has `Cancelled` and `CancelledBy` (the modifier that stopped the hit, such as `"Blocking"`, `"Parrying"` or `"IFrames"`).

```lua
damageModule.Apply(attackerModel, targetModel, {
    Damage = 15,
    Stun = 0.4,
    Blockable = true,
})
```

Skills usually hit through [SkillKit](SkillKit.html) instead of calling this directly.
