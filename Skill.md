---
title: Skill
parent: API Reference
nav_order: 3
---
# Skill

`CombatModule.skill`. What you get from `combat.CreateSkill`. A skill has a server part and a client part. You override the `On...` hooks and leave the rest alone. Inside the hooks, write the skill with [SkillKit](SkillKit.html).

## Hooks you override

| Hook | When it runs |
|---|---|
| `:OnConstruct(...)` | Once, on both sides. |
| `:OnConstructServer(...)` / `:OnConstructClient(...)` | Once, per side. |
| `:ShouldStart(...)` | Return false to refuse the start. Default true. |
| `:OnStartServer(...)` | Skill begins. The skill ends by itself when this returns. |
| `:OnStartClient(...)` | Client visuals and prediction. |
| `:AssumeStart(...)` | Client prediction with no round trip (used with `CheckClientState`). |
| `:OnEndServer()` / `:OnEndClient()` | Skill ended. |

## Control

| Function | What it does |
|---|---|
| `:Start(...)` | Starts the skill (ignored while `Character.DisableSkills` is set). |
| `:End()` / `:Stop()` | Ends it. On the client it sends an `End` request to the server. |
| `:Destroy()` / `:IsDestroyed()` | Cleanup. |
| `:GetName()` / `:GetSkillType()` | Name and type. |
| `:GetState()` | State table (Debounce and so on). |
| `:GetMetadata()` / `:SetMetadata(table)` / `:ClearMetadata()` | Per-skill data. `SetMetadata` is server only. |

## Cooldowns

| Function | What it does |
|---|---|
| `:PlanCooldown(duration)` | Sets the cooldown to apply when the skill ends. Server only. |
| `:ApplyCooldown(duration)` | Starts the cooldown right now. Server only. |
| `:ApplyCancelCooldown()` | Applies the cooldown if the skill has `CooldownOnCancel`. |
| `:CancelCooldown()` / `:ExtendCooldown(duration)` | Clear or lengthen it. Server only. |
| `:GetCooldownRemaining()` / `:GetCooldownDuration()` / `:GetCooldownRatio()` | Read it (client UI uses these). |
| `:GetDebounceEndTimestamp()` | When the cooldown finishes. |
| `:BindCooldown(callback)` | Calls back every frame while it runs. |

## Costs

| Function | What it does |
|---|---|
| `:GetCost()` / `:GetDrain()` | The `Cost` and `Drain` fields. |
| `:GetRequirement()` | Combined cost and drain a character must have to start. |
| `:CreateDamageContainer(damage)` | Builds the table you pass to damage. |

## Class fields

`BlockedByTags`, `RequiredTags`, `MutualExclusives`, `CheckOthersActive`, `CheckedByOthers`, `CheckClientState`, `ParamValidators`, `AllowsMovement`, `CooldownOnCancel`, `Cost`, `Drain`.

## Registry

| Function | What it does |
|---|---|
| `skillLib.getRegistered(name)` | The class registered under a name. |
| `skillLib.getRegisteredSkills()` | Frozen copy of all of them. |
