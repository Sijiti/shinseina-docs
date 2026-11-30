---
title: PartCache
parent: API Reference
nav_order: 16
---
# PartCache

`ReplicatedStorage.Modules.Utilities.PartCache`. A pool of reusable parts, so projectiles and effects don't create and destroy parts constantly. The template part must be **anchored**.

| Function | Returns | What it does |
|---|---|---|
| `PartCache.new(template, cacheSize?, container?)` | cache | Makes a pool from a `BasePart` or `Model` template. |
| `cache:GetPart(cframe?)` | BasePart | Takes a free part (and moves it to `cframe`). Grows the pool if empty. |
| `cache:ReturnPart(part)` | nothing | Gives a part back. |
| `cache:IsInUse(part)` | boolean | Whether it is currently taken. |
| `cache:Update()` | nothing | Applies queued part movement for this frame. |
| `cache:ExpandCache(amount)` | nothing | Adds `amount` parts now. |
| `cache:SetExpandAmount(amount)` | nothing | How many parts to add each time the pool runs empty. |
| `cache:Destroy()` | nothing | Removes the pool and its parts. |

Effects go in `workspace:WaitForChild("Effects")`.