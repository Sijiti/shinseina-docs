---
title: Parkour
parent: Systems
nav_order: 16
tags: [shinseina, system, movement]
---
# Parkour

`StarterPlayer.StarterCharacterScripts.ParkourController` (2190, biggest client script)
Client state machine: vault, climb, ledge hang, bar hang, leap of faith, face-camera.
- Sets `wrap.DisableSkills` during parkour; checks Dash's `IsDashing()`.
- Hangs have no time limit; `State.hangStartTime` still drives bar charge/launch.
- Run = auto-parkour. No jumping.
- Rig/animations: `Workspace.Parkour` (Animate 586).

Related: [Input and Camera](../Systems/Input%20and%20Camera.html) · [Skill Index](../Indexes/Skill%20Index.html) (Dash) · [Status Index](../Indexes/Status%20Index.html) (NoRun, NoDash)
