---
title: Character helpers
parent: API Reference
nav_order: 24
---
# Character helpers

`ReplicatedStorage.Modules.Character`.

## CharacterName

The player's chosen character name, kept in a player attribute.

| Function | What it does |
|---|---|
| `Get(player)` | The name. |
| `Set(player, name)` | Sets it (empty string clears it). |
| `Changed(player, callback)` | Connects to changes. |

## PositionModule

Position history per player, used for lag compensation and validation.

| Function | Returns | What it does |
|---|---|---|
| `Start()` | nothing | Begins recording (server only, once). |
| `Record(player)` | entry or nil | Stores the root part's position now. |
| `GetLatest(player)` | entry or nil | Newest entry. |
| `GetHistory(player)` | list | All stored entries. |
| `GetAt(player, secondsAgo)` | entry or nil | The entry from that long ago. |
| `Clear(player)` | nothing | Forgets the history. |

## AnimationModule

| Function | What it does |
|---|---|
| `Play(character, animationPath, fadeTime, weight, speed)` | Plays an animation from `ReplicatedStorage.Animations` on the character's Animator. |
| `Stop(character, animationName, fadeTime)` | Stops it. |

## EmoteModule

Client side.

| Function | Returns | What it does |
|---|---|---|
| `Play(input)` | string? | Plays the emote whose name matches `input`. |
| `Stop()` | nothing | Stops the current emote. |

## NameData

| Function | What it does |
|---|---|
| `GetNames(gender)` | The list of allowed names. |
| `IsValid(gender, name)` | Whether a name is allowed. Invalid names kick the player. |