---
title: Combat Tag
parent: Systems
nav_order: 4
tags: [shinseina, system, combat]
---
# Combat Tag

`ReplicatedStorage.Modules.Combat.CombatTag` (366)
API: `Tag`, `Set`, `Clear`, `RemoveFrom`, `RemoveSourceTags`, `IsInCombat`, `GetRemaining`, `Hold`, `Release`, `WatchStatuses`, `GetDefaultDuration`, `Shutdown`.
Configuration: Duration, KnockedGrace, DropDuration, StatusGrace. Hold rules keep the tag while Knocked etc.

Drives the player's `InCombat` attribute → hides the Exit button in [Player List](../Systems/Player%20List.html) and blocks exit in [Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html).
Related: [Damage and Healing](../Systems/Damage%20and%20Healing.html) · [Command Index](../Indexes/Command%20Index.html) (combat)
