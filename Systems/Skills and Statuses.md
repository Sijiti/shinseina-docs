---
title: Skills and Statuses
parent: Systems
nav_order: 23
tags: [shinseina, system, combat]
---
# Skills and Statuses

- Skill: `combat.CreateSkill("Name")` in `ReplicatedStorage.Skills.Regular` / `Spells` (auto-registered).
- Status: `combat.CreateStatusEffect` in `Skills.Buffs` / `Debuffs`.

## Skill fields
`BlockedByTags`, `RequiredTags`, `MutualExclusives`, `CheckOthersActive`, `CheckedByOthers`, `CheckClientState` + `AssumeStart` (client prediction), `ParamValidators`, `AllowsMovement`, `CooldownOnCancel`.
Cooldowns: `PlanCooldown` / `ApplyCooldown`. Skill auto-ends when `OnStartServer` returns.

## Status tags
| Tag | Statuses |
|---|---|
| Incapacitated | Stun, Ragdoll, Knocked, Fear, Carried, Grabbing, Talking |
| Busy | Carried, Grabbing, Attacking, HeavyPunch, Talking |
| Guarding | Block, Manashield |

## Status visuals
On/off visuals (Burn, Freeze) send the effect on start and again from the status Janitor with `Cull = false`. See [Effects](../Systems/Effects.html).

Lists: [Skill Index](../Indexes/Skill%20Index.html) · [Status Index](../Indexes/Status%20Index.html)
Related: [Combat Framework](../Systems/Combat%20Framework.html) · [Input and Camera](../Systems/Input%20and%20Camera.html)
