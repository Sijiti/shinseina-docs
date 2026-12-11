---
title: HealModule
parent: API Reference
nav_order: 5.5
---
# HealModule

`ReplicatedStorage.Modules.Combat.HealModule`. Server side.

| Function | Returns | What it does |
|---|---|---|
| `Apply(character, amount)` | number | Heals the Humanoid. Returns the amount actually healed, 0 if dead or `amount <= 0`. |
| `GetMultiplier(character)` | number | Heal multiplier (Antiheal lowers it). 1 if the character has no wrapper. |
