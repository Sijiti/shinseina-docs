---
title: Resources
parent: Systems
nav_order: 21
tags: [shinseina, system, combat]
---
# Resources

Lazy math on the wrapped character: `CreateResource`, `SetResource`, `AddResource`, `SpendResource`, `SetResourceDrain`, `SetResourceDrift(name, source, target, rate, priority)`, `ClearResourceDrift`.
Profiles: `Modules.Combat.ResourceData` (Mana, Temperature).

## Mana
Spent by spells; shown by `MainGui.ManaClient`. Manashield drains it.

## Temperature
- 0 = freeze, 50 = default, 100 = burn; resets to 50 at the limits; drifts to 50 at 1/s.
- `ServerScriptService.Modules.TemperatureService` (`Watch(wrappedCharacter)`) applies Burn / Freeze debuffs at the limits.
- Shown by `MainGui.HealthClient` (colour + Cold/Fire images).

Related: [Status Index](../Indexes/Status%20Index.html) (Burn, Freeze) · [HUD](../Systems/HUD.html) · [Command Index](../Indexes/Command%20Index.html) (resource, temperature, temperaturedrift)
