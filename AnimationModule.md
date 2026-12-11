---
title: AnimationModule
parent: API Reference
nav_order: 24.4
---
# AnimationModule

`ReplicatedStorage.Modules.Character.AnimationModule`.

| Function | What it does |
|---|---|
| `Play(character, animationPath, fadeTime, weight, speed)` | Plays an animation from `ReplicatedStorage.Animations` on the character's Animator. |
| `Stop(character, animationName, fadeTime)` | Stops it. |

Skills play animations through [SkillKit](SkillKit.html) with `move:Animate("Name")`.
