---
title: ShopService
parent: API Reference
nav_order: 11
---
# ShopService

`ServerScriptService.Modules.ShopService`. Item and weapon shops, selling and teaching. Used by `DialogService`; you rarely call it directly.

Shop entries: `{Item = "Herb", Price = 5}` or `{Weapon = "Iron Dagger", Price = 50}`. Modes: Fixed, Limited, Rotating. Keep shop prices at or above `SellPrice`, or players can loop money.

| Function | What it does |
|---|---|
| `GetWares(npcName, shop, config, player, ctx)` | The list of things for sale right now. |
| `GetWare(npcName, shop, config, player, ctx, index)` | One entry by index. |
| `GetPrice(player, entry, config)` | Price of an entry for this player. |
| `Buy(npcName, shop, config, player, ctx, index)` | Buys an entry. |
| `GetWeaponQuote(player, entry, config)` | Weapon price after trade-in: price minus the current weapon's `SellPrice`. Trading down pays the difference. |
| `GetCurrentWeapon(player)` | The weapon the player holds (from the profile). |
| `GetWeaponSellPrice(name)` / `GetSellPrice(name)` | Sell price of a weapon / an item. |
| `Sell(player, name, amount)` | Sells items. |
| `SellWeapon(player, name)` | Sells the weapon. |
| `Knows(player, ability)` | The player already knows a spell or skill. |
| `CanAffordTeach(player, teach)` | Has the currency and items for a `Teach` price. |
| `Teach(player, teach)` | Takes the price and gives `teach.Ability`. |