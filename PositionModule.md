---
title: PositionModule
parent: API Reference
nav_order: 24.2
---
# PositionModule

`ReplicatedStorage.Modules.Character.PositionModule`. Position history per player, used for lag compensation and validation.

| Function | Returns | What it does |
|---|---|---|
| `Start()` | nothing | Begins recording (server only, once). |
| `Record(player)` | entry or nil | Stores the root part's position now. |
| `GetLatest(player)` | entry or nil | Newest entry. |
| `GetHistory(player)` | list | All stored entries. |
| `GetAt(player, secondsAgo)` | entry or nil | The entry from that long ago. |
| `Clear(player)` | nothing | Forgets the history. |
