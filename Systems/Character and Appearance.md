---
title: Character and Appearance
parent: Systems
nav_order: 2
tags: [shinseina, system, character]
---
# Character and Appearance

`ReplicatedStorage.Modules.Character`:
| Module | Lines | Role |
|---|---|---|
| AppearanceModule | 478 | apply race/skin/hair/face/outfit |
| CharacterActions | 568 | `ObtainSkill` etc. |
| NameData | 1179 | `GetNames(gender)`, `IsValid`, `GetSortKey` |
| RaceColors | 59 | race skin colours |
| PositionModule | 116 | positioning |
| EmoteData / EmoteModule | 86 / 163 | emotes (`EmoteController` client) |
| AnimationModule | 66 | animation loading |
| CharacterName | 30 | display names (`ChatNameController`, `NameClient`) |

- Outfits: `Assets.Outfits` + `Modules.Combat.OutfitData` (catalog ids → template ids via `game:GetObjects`).
- Animations: `ReplicatedStorage.Animations.<Folder>`; editable saves in `ServerStorage.RBX_ANIMSAVES` (Dummy, WeaponRig).
- Assets: Faces, Races, Emotes, Skies, Decals.

Related: [Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html) · [Command Index](../Indexes/Command%20Index.html) (race, skin, hair, face, gender, name, outfit, emote)
