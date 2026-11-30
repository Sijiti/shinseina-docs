---
title: ReputationService
parent: API Reference
nav_order: 14
---
# ReputationService

`ServerScriptService.Modules.ReputationService`. A whole-number reputation score in `profile.Data.Reputation`. Quest rewards can give it.

| Function | Returns | What it does |
|---|---|---|
| `Get(player)` | number | Current reputation, 0 if no profile. |
| `Set(player, amount)` | boolean | Sets it. `amount` must be a whole number. |
| `Add(player, amount)` | boolean | Adds (negative lowers it). Zero or non-whole returns false. |
| `Has(player, minimum)` | boolean | Reputation is at least `minimum`. |