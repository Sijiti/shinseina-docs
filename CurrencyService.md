---
title: CurrencyService
parent: API Reference
nav_order: 9
---
# CurrencyService

`ServerScriptService.Modules.CurrencyService`. The player's money, stored in `profile.Data.Currency`. Shown as gold and silver (100 silver = 1 gold) but stored as one number.

| Function | Returns | What it does |
|---|---|---|
| `GetName()` | string | Currency name. |
| `Get(player)` | number | Balance. 0 if no profile. |
| `Set(player, amount)` | boolean | Sets the balance. False if no profile or not a finite number. |
| `Add(player, amount)` | boolean | Adds. `amount` must be finite and above 0. |
| `CanAfford(player, amount)` | boolean | Balance is at least `amount`. |
| `Spend(player, amount)` | boolean | Subtracts if affordable, otherwise false and nothing changes. |
| `Sync(player)` | nothing | Sends the balance to the client (`ItemPackets.currency`). Set calls it for you. |