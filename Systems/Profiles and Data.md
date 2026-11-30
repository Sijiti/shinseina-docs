---
title: Profiles and Data
parent: Systems
nav_order: 18
tags: [shinseina, system, data]
---
# Profiles and Data

- `ServerScriptService.Modules.ProfileService` (2248, library) + `Profiles` (73, `Profiles.Get(player)`).
- `ServerScriptService.Scripts.PlayerHandler` (656): profile load, spawning, skills on spawn, lives, death wipe, exit to menu. `Whitelist` module; `ProfileTemplate` in its Configuration.
- `SlotDataHandler` (178): hotbar slot saves (`BackpackPackets`).

## Profile.Data (main keys)
Customization (Race, ...), Inventory, Items, Weapon, Currency, Reputation, Quests, Dialogs, DialogFlags, Lives, LogSpot.

## Lives and wipe
3 Lives; 0 = wipe. Wipe resets Items, Quests, Dialogs, DialogFlags and Currency too. `wipe` command sets Lives to 1 and kills.
Studio wipes the profile when a playtest ends.

Related: [Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html) · [Inventory](../Systems/Inventory.html) · [Economy](../Systems/Economy.html) · [Quests](../Systems/Quests.html) · [Dialog and NPCs](../Systems/Dialog%20and%20NPCs.html) · [HUD](../Systems/HUD.html) (LivesClient)
