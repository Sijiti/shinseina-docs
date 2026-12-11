---
title: EffectModule
parent: API Reference
nav_order: 8
---
# EffectModule

`ReplicatedStorage.Modules.Replication.EffectModule`. Sends visual effects from the server to clients. Effects live in `ReplicatedStorage.Assets.Effects.<Name>` and are client only.

| Function | Returns | What it does |
|---|---|---|
| `CreateEffect(name)` | effect module | Template for a new effect module. |
| `Get(name)` | effect module or nil | Loads an effect module by name. Warns `Could not find effect: <name>` if it doesn't exist. |
| `Register(directory)` | nothing | Registers a folder of effects. Must run before `Initialize`. |
| `Initialize()` | nothing | Client startup. |
| `IsInitialized()` | boolean | Whether startup finished. |
| `new(nameOrModule, args?)` | effect instance | Makes an effect from a name (or module) and arguments. |
| `Play(name, ...)` | any | Shortcut for `new(name, {...}):Start()`. |
| `:Start(target?)` | any | Plays it. On the server `target` can be a player (with `Mode = "Exclude"` it goes to everyone else). |

Refer to effects by name. Skills don't `require` effect modules.

```lua
effectModule.new("Ignis", {"Impact", position}):Start()
```

Instance properties: `Cull` (default on, 250 studs; `false` plays for everyone), `Range`, `Replicate`, `Mode`.

## Writing an effect

```lua
local module = effectModule.CreateEffect("IceWallWindup")

module.Args = "part, bool"
module.Reliable = true

function module:OnStart(root, enable)
end

return module
```

- `module.Args` types the arguments (`part`, `bool`, `number`, `string`, `vec3`, `byte`, `int`, `any`...), so they travel as a typed ByteNet packet. Set it in the script, not as an attribute.
- `module.Reliable = true` sends it on the reliable packet. Use it for effects that must not be lost (start/stop pairs).
- `EffectModule.EffectSchemas` reads these when the game starts.
- Sounds that other players should hear are played inside an effect.
