---
title: HudSignals
parent: API Reference
nav_order: 25
---
# HudSignals

`ReplicatedStorage.Modules.Gui.HudSignals`. Signals for hiding the HUD (such as `DialogHudHidden`). Client side.

| Function | What it does |
|---|---|
| `Bind(key, signal, callback)` | Connects a callback and **replaces** the previous binding with the same key. Use it in GUIs that reset on spawn so connections do not pile up. |
