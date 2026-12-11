---
title: ColorUtilities
parent: API Reference
nav_order: 18
---
# ColorUtilities

`ReplicatedStorage.Modules.Utilities.ColorUtilities`. Color math used by race colors and customization.

| Function | What it does |
|---|---|
| `GetColorDistance(a, b)` | Distance between two `Color3` values in RGB space. |
| `GetDistanceToSegment(point, a, b)` | Distance from a color to the line between two colors. |
| `IsColorOnGradient(color, hexColors, tolerance)` | True if the color lies on the gradient of the given hex colors. A single color is compared directly. |
| `IsColorWithinTolerance(color, hexColors, tolerance)` | True if the color is close to any one of the hex colors. |
| `EvaluateColorSequence(sequence, timePoint)` | The color of a `ColorSequence` at a time from 0 to 1. |
| `FindTimeForColor(sequence, color)` | The time on the sequence whose color is nearest. |
| `GetDistanceToSequence(color, sequence)` | How far a color is from the closest point on a sequence. |
