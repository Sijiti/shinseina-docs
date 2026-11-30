---
title: StatusEffect
parent: API Reference
nav_order: 4
---
# StatusEffect

`CombatModule.statusEffect`. What you get from `combat.CreateStatusEffect`. Statuses put `Tags` on a character (Stun, Busy, Guarding...) and can change Humanoid values or damage.

## Hooks you override

| Hook | When it runs |
|---|---|
| `:OnConstruct(...)`, `:OnConstructServer(...)`, `:OnConstructClient(...)` | On creation. |
| `:OnStartServer()` / `:OnStartClient()` | Status becomes active. |
| `:OnEndServer()` / `:OnEndClient()` | Status ends. |
| `:HandleDamage(modified, original, source)` | Return a changed damage value. Runs in priority order. |

## Control

| Function | What it does |
|---|---|
| `:Start(time?)` | Activates the status, optionally for `time` seconds. Server only. |
| `:Stop()` / `:End()` | Ends it. |
| `:Pause()` / `:Resume()` | Freezes and unfreezes the timer. |
| `:Destroy()` / `:IsDestroyed()` | Cleanup. |
| `:SetState(patch, clearKeys?)` / `:GetState()` | Status state table (`IsActive` and so on). |
| `:GetStartTimestamp()` / `:GetEndTimestamp()` | When it began and when it will end. |
| `:GetTags()` / `:HasTag(tag)` | Tags it carries. |
| `:SetMetadata(table)` / `:GetMetadata()` / `:ClearMetadata()` | Free data on the status. |
| `:SetHumanoidData(props, priority)` | Overrides Humanoid values (walk speed, jump) while active. |
| `:ClearHumanoidData()` / `:GetHumanoidData()` | Remove or read them. |
| `:GetModificationPriority()` | The `DamageModificationPriority` field, sets the order of `HandleDamage`. |
| `:CreateDamageContainer(damage)` | Builds a damage table. |

## Registry

`statusEffectLib.getRegistered(name)` returns the class for a name.