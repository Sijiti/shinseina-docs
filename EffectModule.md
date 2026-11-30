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
| `Register(directory)` | nothing | Registers a folder of effects. Must run before `Initialize`. |
| `Initialize()` | nothing | Client startup. |
| `IsInitialized()` | boolean | Whether startup finished. |
| `new(moduleData, singleArgs?)` | effect instance | Makes an effect from a module and arguments. |
| `:Start(target)` | any | Plays it. On the server `target` can be a player (with `Mode = "Exclude"` it goes to everyone else). |

Default culling range is 250 studs. Set `Cull = false` for effects that must always play (Burn, Freeze). Add a typed entry in `EffectModule.EffectSchemas` to type its arguments.

```lua
effectModule.new(effects.Fireball, {position}):Start()
```