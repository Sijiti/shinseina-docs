---
title: HitboxModule
parent: API Reference
nav_order: 7
---
# HitboxModule

`ReplicatedStorage.Modules.Combat.HitboxModule`. Server hit detection, lag compensated through chrono.

| Function | Returns | What it does |
|---|---|---|
| `Create()` | hitbox | New hitbox. Set shape, size, `DetectionMode`, then `:Start()`. |
| `CreateQuery(owner?, lagCompensation?)` | query | One-shot query (no ongoing hitbox); `lagCompensation` rewinds targets to the attacker's view. |
| `:Start()` | nothing | Begins detecting. Errors if `DetectionMode` is not valid. |
| `:Stop()` | nothing | Ends it (reason "Manual"); destroys it if `AutoDestroy` is set. |
| `:Destroy()` | nothing | Removes it from the registry. |
| `:FindHitbox(key)` | hitbox? | Gets a running hitbox by its key. |
| `CountActive()` | number | Live hitboxes. |

The module has many more shape and filter options; see the types in `HitboxModule.Types`.