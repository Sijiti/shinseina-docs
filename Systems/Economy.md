---
title: Economy
parent: Systems
nav_order: 9
tags: [shinseina, system, world]
---
# Economy

| Module | Lines | Role |
|---|---|---|
| ItemService | 279 | stacking consumable tools; Use takes item first, refunds on failure |
| CurrencyService | 106 | `profile.Data.Currency` |
| ShopService | 388 | Fixed/Limited/Rotating shops, buy/sell, weapon trade-in, Teach |
| ReputationService | 53 | `Get`, `Set`, `Add`, `Has` on `profile.Data.Reputation` |

- Items: `ReplicatedStorage.Modules.Items.ItemData` (templates in `Assets.Items`). See [Item Index](../Indexes/Item%20Index.html).
- Currency display: `CurrencyFormat` (100 silver = 1 gold, display only). Client: `CurrencyController`, `MainGui.CurrencyFrame`.
- Shop entries: `{Item = "Herb", Price = 5}` / `{Weapon = "Iron Dagger", Price = 50}`. Keep price ≥ SellPrice.
- Weapon trade-in: price minus current weapon's SellPrice; trading down pays the difference.
- Selling = hold the item out during the sell step. Sound `Assets.Sounds.Items.Sell` from the NPC.
- Default shop texts: `shopTexts` at the top of DialogService.

Related: [Dialog and NPCs](../Systems/Dialog%20and%20NPCs.html) · [Inventory](../Systems/Inventory.html) · [Weapons](../Systems/Weapons.html) · [Quests](../Systems/Quests.html)
