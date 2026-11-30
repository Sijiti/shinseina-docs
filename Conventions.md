---
title: Conventions
nav_order: 6
tags: [shinseina, reference]
---
# Conventions

## Code
- camelCase everywhere, no comments in code.
- Small numbers as plain decimals (`0.001`), never scientific notation.
- Tunable numbers live in a `Configuration` folder (NumberValues) next to the script/skill.
- Networking is [ByteNet](Systems/ByteNet%20Networking.html) only. No new RemoteEvents/RemoteFunctions.
- Visuals are client-only: the server sends an [Effect](Systems/Effects.html), it never clones particles, plays sounds or tweens transparency.
- No script drafts (no collaborative-editing commit step).

## UI
- UI tweens are always `Enum.EasingStyle.Linear`.
- UI "black" is `9,9,8`, never `0,0,0`.
- Hotbar tool slot look (`MainGui.BackpackClient.ToolFrame`) is the template for matching UI. See [HUD](Systems/HUD.html).

## Design
- PC only (no gamepad/mobile yet).
- No jumping.
- Character heads are 0.001 transparency on purpose (fixes R6 clothing texture quality).
- Intended, not bugs: Requiem multi-hits the same target; fireball through a wall the caster hugs; punches through walls; stun cancels Ignis.

## Studio workflow
- Edit only in Edit mode. Studio id changes every reopen.
- Playtest after changes, except one-value tweaks.
