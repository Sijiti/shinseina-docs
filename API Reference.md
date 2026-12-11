---
title: API Reference
nav_order: 2
has_children: true
permalink: /api.html
---
# API Reference

Every public function of the main modules: signature, what it does, return value and where it runs.

| Module | Path | Runs on |
|---|---|---|
| [CombatModule](CombatModule.html) | `ReplicatedStorage.Modules.Combat.CombatModule` | Both |
| [Character](Character.html) | `CombatModule.character` | Both |
| [Skill](Skill.html) | `CombatModule.skill` | Both |
| [SkillKit](SkillKit.html) | `Modules.Combat.SkillKit` | Both |
| [StatusEffect](StatusEffect.html) | `CombatModule.statusEffect` | Both |
| [DamageModule and HealModule](Damage-and-Heal.html) | `Modules.Combat` | Server |
| [ProjectileModule](ProjectileModule.html) | `Modules.Combat.ProjectileModule` | Both |
| [HitboxModule](HitboxModule.html) | `Modules.Combat.HitboxModule` | Server |
| [EffectModule](EffectModule.html) | `Modules.Replication.EffectModule` | Both |
| [CurrencyService](CurrencyService.html) | `ServerScriptService.Modules.CurrencyService` | Server |
| [ItemService](ItemService.html) | `ServerScriptService.Modules.ItemService` | Server |
| [ShopService](ShopService.html) | `ServerScriptService.Modules.ShopService` | Server |
| [QuestService](QuestService.html) | `ServerScriptService.Modules.QuestService` | Server |
| [InventoryModule](InventoryModule.html) | `ServerScriptService.Modules.InventoryModule` | Server |
| [ReputationService](ReputationService.html) | `ServerScriptService.Modules.ReputationService` | Server |
| [TemperatureService](TemperatureService.html) | `ServerScriptService.Modules.TemperatureService` | Server |
| [PartCache](PartCache.html) | `Modules.Utilities.PartCache` | Both |
| [SoundModule](SoundModule.html) | `Modules.Utilities.SoundModule` | Client |
| [Color and particle helpers](Utilities.html) | `Modules.Utilities` | Both |
| [CameraShakeModule](CameraShakeModule.html) | `Modules.Utilities.CameraShakeModule` | Client |
| [RagdollModule](RagdollModule.html) | `Modules.Combat.RagdollModule` | Both |
| [CombatTag](CombatTag.html) | `Modules.Combat.CombatTag` | Server |
| [Targeting and weapons](Targeting-and-Weapons.html) | `Modules.Combat` | Both |
| [ItemData and CurrencyFormat](Items-and-Currency-Data.html) | `Modules.Items` | Both |
| [Character helpers](Character-Helpers.html) | `Modules.Character` | Both |
| [HudSignals and DialogUtil](Gui-Helpers.html) | `Modules.Gui`, `Modules.Dialog` | Client |

Descriptions were written from reading the code, which has no comments. If one is wrong, the code is the truth.
