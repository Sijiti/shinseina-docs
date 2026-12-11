---
title: SkillKit
parent: API Reference
nav_order: 3.5
---
# SkillKit

`ReplicatedStorage.Modules.Combat.SkillKit`. The toolkit skills are written with. Make a `move` at the top of `OnStartServer` or `OnStartClient` and call its methods. Everything a move starts (held statuses, hitboxes, stun listeners) is cleaned up when the skill ends.

Every skill and spell uses it except Block, Manashield, Cast, Carry, Dash and Fishing. Weapon attacks go through `SkillBases.Melee`, Soulraze1-3 through `SkillBases.Soulraze`.

```lua
local kit = require(combatModules.SkillKit)

function lux:OnStartServer()
	local move = kit.new(self)

	if not move:Wait(0.17) then return end

	move:GlobalEffect("Lux", move.Character, duration)

	move:Wait(0.17)
	move:Cooldown(duration + 2)
end

function lux:OnStartClient()
	local move = kit.new(self)

	move:Swing()
	move:Animate("Lux")
end
```

## Creating a move

| Function | Returns | What it does |
|---|---|---|
| `kit.new(skill, options?)` | move | `options.Interruptible = true` makes a stun cancel the move until `Commit` is called. |

Fields: `Skill`, `Wrap` (combat character), `Character` (Model), `Root` (HumanoidRootPart), `Janitor` (the skill's), `StartTime`, `Stunned`, `Interruptible`.

## Timing and stuns

| Function | Returns | What it does |
|---|---|---|
| `:Wait(seconds)` | boolean | Waits. Returns false if the move was stunned (Interruptible, before `Commit`) or the root is gone; a stun ends the wait at once. Use `if not move:Wait(t) then return end`. |
| `:WaitUntil(seconds)` | boolean | Waits until `seconds` after the move started. Returns at once if that time has passed. For a fixed total `Duration`. |
| `:Alive()` | boolean | Root still exists and the move isn't stunned. Refreshes `Root`. |
| `:Commit()` | nothing | Stops listening for stuns. Call it when the attack comes out. |
| `:OnStun(callback)` | nothing | Runs `callback` if a stun cancels the move. |

## Cooldowns and endlag

| Function | What it does |
|---|---|
| `:PlanCooldown(seconds)` | Cooldown applied when the skill ends (also on cancel with `CooldownOnCancel`). |
| `:Cooldown(seconds)` | Starts the cooldown now. |
| `:Endlag(seconds)` | Applies the Endlag status to the caster. Does nothing for 0 or nil. Returns the status. |

## Statuses

Status names are looked up in `Skills.Buffs`, then `Skills.Debuffs`. A status class works too.

| Function | Returns | What it does |
|---|---|---|
| `:Status(name, duration?, ...)` | status | Puts a status on the caster. With no duration it lasts until the skill ends. Extra arguments go to the status's `new`. |
| `:Slow(speed)` | status | Sets the caster's walk speed until the skill ends. `Slow(0)` roots them. |
| `:ApplyStatus(target, name, duration?, ...)` | status or nil | Puts a status on a target Model or combat character. nil if the target is gone. |

Slow statuses in the default Increment mode add up. To re-apply a slow, destroy the old one first (Alure does this).

## Hitting

| Function | Returns | What it does |
|---|---|---|
| `:Hit(target, spec, source?)` | nothing | Damages one target with a hit spec. |
| `:Hitbox(spec, shared?)` | hitbox | Spawns a hitbox and hits everything it touches with the spec. `shared` is a second spec merged under the first (the first wins), for several hitboxes that deal the same hit. |
| `:Projectile(fields, hit)` | projectile | Creates a `ProjectileModule` projectile from `fields` (plus `OnStop`/`OnUpdate` callbacks) and hits what it touches with the `hit` spec. |

### Hit spec

| Field | What it does |
|---|---|
| `Damage` | Damage table for `DamageModule.Apply`, or a function returning one. Copied per hit. |
| `Push` | Knockback direction: a Vector3, a `function(targetRoot, source)`, `"Toward"` (pull to the caster), or by default away from `Center` or the caster. |
| `Launch`, `LaunchDivisor` | Tilts the knockback upward by `Launch` degrees. |
| `Status` | Statuses for the target: `{"Fear", 1.5}` or a list like {% raw %}`{{"Fear", 1.5}, {"Slow", 2, 8, When = "Blocked"}}`{% endraw %}. Entry: name, duration, then extra arguments. `When`: `"Hit"` (default), `"Blocked"` or `"Always"`. |
| `OnHit(target, targetRoot, result, source)` | Runs after a clean hit. |
| `OnBlocked(target, targetRoot, result, source)` | Runs when the target blocked. |
| `Effect`, `Sound`, `Extra` | Hit effects (`Effect = false` skips the punch effect; `Extra` adds effects by name, or a function returning them). `Effects` replaces them all. |
| `Hurt` | `false` skips the hurt reaction. |
| `Self` | `true` allows hitting the caster. |
| `NeedsRoot` | `false` allows targets without a root. |

Hitbox-only fields: `Size`, `CFrame` (default the caster's root), `Offset`, `Duration` (none = one check), `Shape`, `VelocityPrediction`, `WallCheck`, `WallCheckOrigin`, `Hits` (shared table so a target is hit once across hitboxes), `Once` (default true), `Filter`, `OnTouch(target)`, `Persist` (outlives the skill).

## Effects

Effects are named by string. See [EffectModule](EffectModule.html).

| Function | What it does |
|---|---|
| `:Effect(name, ...)` | Plays an effect for nearby players. |
| `:GlobalEffect(name, ...)` | Plays it for everyone (`Cull = false`). |
| `:EffectWith(properties, name, ...)` | Plays it with instance properties set, e.g. `{Replicate = false}`. |

## Positions and targets

| Function | Returns | What it does |
|---|---|---|
| `:Facing()` | CFrame | Caster's root CFrame. |
| `:Ahead(distance, height?)` | CFrame | Point in front of the caster. |
| `:FlatLook()` | Vector3 | Look direction without the vertical part. |
| `:RaycastParams(extra?)` | RaycastParams | Ignores the caster, Entities and Effects. |
| `:Ground(position, depth?, drop?)` | Vector3 | Ground under a point. |
| `:Closest(range)` | Model? | Nearest target. |
| `:GetWrap(model)` | combat character | Combat character of a model. |

## Client

| Function | What it does |
|---|---|
| `:Animate(name, speed?)` | Plays an animation by name from `ReplicatedStorage.Animations.Combat` (an Animation instance also works). Stops if the move is stunned. Warns if the name isn't found. |
| `:Swing()` | Plays the swing sound. |

Sounds other players should hear go in an effect, not the skill.
