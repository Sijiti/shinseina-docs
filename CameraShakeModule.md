---
title: CameraShakeModule
parent: API Reference
nav_order: 19
---
# CameraShakeModule

`ReplicatedStorage.Modules.Utilities.CameraShakeModule`. Client camera shake. Shake types live inside it (`BounceShake`, `KickShake`, `PerlinShake`) with ready-made `Presets`.

| Function | Returns | What it does |
|---|---|---|
| `Shake(shake)` | nothing | Starts a shake object on the current camera. |
| `Update(deltaTime)` | nothing | Advances all active shakes (called each frame by the camera controller). |
| `GetOffset()` | CFrame | The current combined shake offset to add to the camera. |
| `SetStrengthScale(scale)` | nothing | Global strength multiplier (for a settings slider). |
| `Enable()` / `Disable()` | nothing | Sets the multiplier to 1 / 0. |