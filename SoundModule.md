---
title: SoundModule
parent: API Reference
nav_order: 17
---
# SoundModule

`ReplicatedStorage.Modules.Utilities.SoundModule`. Plays sounds from templates in `Assets.Sounds`. Client side only (see the rule: no sounds from server code).

| Function | Returns | What it does |
|---|---|---|
| `Play(template, parent, lifetime?, pitch?)` | Sound | Clones the template into `parent`, plays it, and removes it after `lifetime`. |
| `Randomize(sound)` | Sound | Sets the playback speed to a random value in the sound's range. |
| `SetPitch(sound, pitch)` | Sound | Playback speed = base speed × `pitch`. |