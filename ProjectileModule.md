---
title: ProjectileModule
parent: API Reference
nav_order: 6
---
# ProjectileModule

`ReplicatedStorage.Modules.Combat.ProjectileModule`. The server simulates; clients only draw the visuals (`Effects.Projectile`).

## Create and run

| Function | Returns | What it does |
|---|---|---|
| `Create()` | projectile | New projectile object. Set its fields (motion, speed, hit callback) then call `:Start()`. |
| `:Start()` | nothing | Starts the simulation. |
| `:Stop()` | nothing | Ends it early (reason "Manual"). |
| `:Destroy()` | nothing | Ends it (reason "Destroyed"). |
| `:IsActive()` | boolean | Still flying. |
| `:GetPosition()` / `:GetVelocity()` | Vector3? | Where it is, how fast. |
| `:ResetHits()` | nothing | Forgets which targets were already hit, so pierce or bounce can hit again. |
| `Initialize()` | nothing | Sets the system up. Call once. |
| `CountActive()` | number | Live projectiles. |

## Motion

| Function | What it does |
|---|---|
| `Motion(name, params)` | Picks a motion: `Linear`, `Wave`, `Bezier`, `Homing`. |
| `Sequence(motions)` | Chains motions one after another (phases). |
| `GetAimDirection(character, mode, aimDirection?, maxAngle?)` | Direction to fire in: `"Mouse"` or `"Facing"`, clamped to `maxAngle`. |
| `GetMouseDirection(origin, ignore?)` | Direction from `origin` to the mouse position (client). |
| `AddBarrier(part, owner?)` | Makes a part block projectiles. Returns a function that removes the barrier. |

Behaviours: Pierce, Bounce, Stick, Split. Guaranteed homing does not sync to clients.