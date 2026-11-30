---
title: TemperatureService
parent: API Reference
nav_order: 15
---
# TemperatureService

`ServerScriptService.Modules.TemperatureService`. Reacts to the Temperature resource (0 freeze, 50 default, 100 burn).

| Function | What it does |
|---|---|
| `Watch(wrappedCharacter)` | Starts watching a character. At the limits it applies Freeze or Burn, then resets the value to 50. Does nothing if already watched or the character has no Temperature resource. |

Temperature drifts back to 50 at 1 per second (a `SetResourceDrift` set up from `ResourceData`).