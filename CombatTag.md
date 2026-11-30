---
title: CombatTag
parent: API Reference
nav_order: 21
---
# CombatTag

`ReplicatedStorage.Modules.Combat.CombatTag`. Tracks "in combat". It drives the player's `InCombat` attribute, which blocks the Exit button.

| Function | Returns | What it does |
|---|---|---|
| `GetDefaultDuration()` | number | Default tag time in seconds (from a configuration value). |
| `Tag(target, source, duration)` | nothing | Tags `target` as in combat because of `source`. Ignores durations at or below 0. |
| `Set(target, duration)` | boolean | Sets the remaining time directly. |
| `Clear(target)` | nothing | Removes all tags. |
| `RemoveFrom(target, source)` | boolean | Removes the tag caused by one source. |
| `RemoveSourceTags(source)` | number | Removes every tag a source caused (for example when it dies). Returns the count. |
| `IsInCombat(target)` | boolean | In combat now. |
| `GetRemaining(target)` | number | Seconds left. |
| `Hold(target, key, start)` | boolean | Keeps the tag on while something (a status) is active, under a key. |
| `Release(target, key, after?)` | nothing | Lets go of a hold, optionally after a delay. |
| `WatchStatuses(player, wrap)` | nothing | Holds the tag automatically while certain statuses are on. |
| `Shutdown()` | nothing | Stops tagging (server closing). |

`target` can be a player or a character.