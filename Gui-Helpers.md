---
title: HudSignals and DialogUtil
parent: API Reference
nav_order: 25
---
# HudSignals and DialogUtil

## HudSignals

`ReplicatedStorage.Modules.Gui.HudSignals`. Signals for hiding the HUD (such as `DialogHudHidden`).

| Function | What it does |
|---|---|
| `Bind(key, signal, callback)` | Connects a callback and **replaces** the previous binding with the same key. Use it in GUIs that reset on spawn so connections do not pile up. |

## DialogUtil

`ReplicatedStorage.Modules.Dialog.DialogUtil`. Measures dialog text ignoring rich text tags.

| Function | Returns | What it does |
|---|---|---|
| `GetVisibleLength(text)` | number | Length of the text as shown. |
| `GetVisibleCharacters(text)` | list | The characters one by one (the typewriter uses this). |