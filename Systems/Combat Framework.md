---
title: Combat Framework
parent: Systems
nav_order: 3
tags: [shinseina, system, combat]
---
# Combat Framework

`ReplicatedStorage.Modules.Combat.CombatModule` (~3.9k lines across submodules)

| Submodule | Lines | Role |
|---|---|---|
| character | 1111 | wrapped character, resources, skills, statuses |
| skill | 804 | skill lifecycle, cooldowns, validators |
| statusEffect | 549 | statuses + tags |
| client | 337 | client side, prediction |
| server | 264 | server side, `startCombat` handshake |
| message | 177 | `DefineMessage` skill messages |
| types | 156 | shared types |
| util / janitor / signal | ~320 | helpers |
| holdableSkill | 91 | hold-to-charge skills |

- Network: `Modules.Packets.CombatPackets` (typed sync ops, `generic`, `requestSkill`, `skillMessage`, `skillMessageUnreliable`, `startCombat`). See [ByteNet Networking](../Systems/ByteNet%20Networking.html).
- Client handshake: client sends `startCombat`, server replies with the character snapshot.
- Players get skills in `PlayerHandler` via `actions.ObtainSkill(profile, character, name)`. See [Profiles and Data](../Systems/Profiles%20and%20Data.html).
- Spells cast through `SpellModule` (349) with a key `Pattern`.
- `TargetModule` (93), `RagdollModule` (296), `SkillBases.Shadowraze` (shared base for Shadowraze1-3).

Related: [Skills and Statuses](../Systems/Skills%20and%20Statuses.html) · [Damage and Healing](../Systems/Damage%20and%20Healing.html) · [Hitboxes](../Systems/Hitboxes.html) · [Projectiles](../Systems/Projectiles.html) · [Resources](../Systems/Resources.html) · [Combat Tag](../Systems/Combat%20Tag.html) · [Effects](../Systems/Effects.html)
