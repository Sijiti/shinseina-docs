---
title: CurrencyFormat
parent: API Reference
nav_order: 23.5
---
# CurrencyFormat

`ReplicatedStorage.Modules.Items.CurrencyFormat`. Turns one number into gold and silver (100 silver = 1 gold).

| Function | Returns | What it does |
|---|---|---|
| `Split(amount)` | `gold, silver` | Splits the amount (rounded down, never below 0). |
| `Format(amount)` | string | Plain text. |
| `FormatRich(amount)` | string | Rich text with colors. |
