---
title: CharacterName
parent: API Reference
nav_order: 24
---
# CharacterName

`ReplicatedStorage.Modules.Character.CharacterName`. The player's chosen character name, kept in a player attribute.

| Function | What it does |
|---|---|
| `Get(player)` | The name. |
| `Set(player, name)` | Sets it (empty string clears it). |
| `Changed(player, callback)` | Connects to changes. |
