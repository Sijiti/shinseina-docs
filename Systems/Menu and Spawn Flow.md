---
title: Menu and Spawn Flow
parent: Systems
nav_order: 15
tags: [shinseina, system, data, ui]
---
# Menu and Spawn Flow

1. `ReplicatedFirst.ClientPreloader` (54).
2. `StarterGui.PlayGui.MenuController` (144): Play screen → `MenuPackets.pressPlay`.
3. New character → `StarterGui.CustomizationGui.CustomizationController` (1223) → `CustomizationPackets.finishCustomization` (invalid values kick).
4. Character spawns into `workspace.Entities`.

## Exit to menu
Player List Exit button → `MenuPackets.exitToMenu`. `PlayerHandler` checks (pressed Play, profile active, alive, in Entities, not in combat, 1 s rate limit), saves LogSpot, sends `returnToMenu`, `LoadCharacter` into the SpawnBox. Play returns them where they left.
On `returnToMenu`, `MenuController` calls `SpellModule.Cancel()` so an open spellcasting menu closes (the cast fails).
`pressPlay` is ignored once played and between a wipe and the next spawn.

Places: `Workspace.SpawnBox`, `Workspace.CustomizationBox`.
Related: [Profiles and Data](../Systems/Profiles%20and%20Data.html) · [Character and Appearance](../Systems/Character%20and%20Appearance.html) · [Player List](../Systems/Player%20List.html) · [Combat Tag](../Systems/Combat%20Tag.html)
