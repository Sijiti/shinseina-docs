---
title: RagdollModule
parent: API Reference
nav_order: 20
---
# RagdollModule

`ReplicatedStorage.Modules.Combat.RagdollModule`. Ragdolls R6 characters (it waits for the `Torso`).

| Function | What it does |
|---|---|
| `Setup(character)` | Prepares the character's joints for ragdolling. Run once per character. |
| `Toggle(character, enabled, carryPlayer?, skipGetUp?)` | Turns the ragdoll on or off. Skips if the `Ragdolled` attribute already matches. `carryPlayer` is used while being carried; `skipGetUp` skips the get-up animation. |