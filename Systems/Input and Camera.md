---
title: Input and Camera
parent: Systems
nav_order: 13
tags: [shinseina, system, movement]
---
# Input and Camera

StarterCharacterScripts:
| Script | Lines | Role |
|---|---|---|
| InputHandler | 484 | keybinds → skills (M1, R, F block, V carry, Q dash, spell casting) |
| CameraController | 274 | camera, Carried handling |
| Animate | 450 | character animation |
| Health | 1 | disables default health script |

StarterPlayerScripts: `CombatController` (client combat boot), `ReplicationHandler`, `GuiScaler`, `RagdollGetUpClient` (150).

Related: [Skills and Statuses](../Systems/Skills%20and%20Statuses.html) · [Parkour](../Systems/Parkour.html) · [Character and Appearance](../Systems/Character%20and%20Appearance.html)
