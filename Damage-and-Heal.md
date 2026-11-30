---
title: DamageModule and HealModule
parent: API Reference
nav_order: 5
---
# DamageModule and HealModule

`ReplicatedStorage.Modules.Combat.DamageModule` and `HealModule`. Server side.

## DamageModule

| Function | Returns | What it does |
|---|---|---|
| `Apply(attacker, target, info)` | `DamageContext?` | Runs the whole hit: modifiers, block, parry, knockback, then damage. Returns nil (with a warning) if an argument is missing. |
| `Calculate(attacker, target, info)` | `DamageContext` | Works out the result without applying it. |
| `Knock(targetWrap)` | nothing | Puts the target in Knocked, Stun and Ragdoll for the knock duration. |
| `CreateModifier(name, priority, func)` | nothing | Adds a global modifier. `func(attacker, target, context)` can edit the context, for example cancel the hit. |

`info` fields: `Damage`, `Stun`, `Ragdoll`, `Knockback = {MaxForce, Speed, Duration, Direction}`, `Blockable`, `Blockbreak`, `DrainResource`.

```lua
damageModule.Apply(attackerModel, targetModel, {
    Damage = 15,
    Stun = 0.4,
    Blockable = true,
})
```

## HealModule

| Function | Returns | What it does |
|---|---|---|
| `Apply(character, amount)` | number | Heals the Humanoid. Returns the amount actually healed, 0 if dead or `amount <= 0`. |
| `GetMultiplier(character)` | number | Heal multiplier (Antiheal lowers it). 1 if the character has no wrapper. |