---
title: Dialog and NPCs
parent: Systems
nav_order: 8
tags: [shinseina, system, world]
---
# Dialog and NPCs

Server-authoritative.
- `ServerScriptService.Modules.DialogService` (1093) + `Dialogs.<Npc>`.
- `Scripts.DialogHandler` (153): any model with attribute `Dialog = <module>` gets a ClickDetector. Stage: Locked → NotFirstTime (if `Data.Dialogs[npc]`) → FirstTime.
- Client: `StarterGui.DialogGui.DialogClient` (338): typewriter, vowel/consonant blip pitch, click to hurry.
- `Talking` debuff locks movement/skills/parkour/equips.
- `CivilianOwnership` keeps civilian parts server-owned.

## Packets (DialogPackets)
`dialogLine`, `dialogEnd` (S→C), `dialogChoose` (uint8, 0 = Bye), `dialogHurry`. Server enforces type time; one hurry per line at HurryTypeSpeed 105.

## Module shape
`{DisplayName, FirstTime, NotFirstTime, Shop, CompletedDialog, CancelledDialog}`, `buildLines(greeting)` helper.
Line: `Text`, `Condition`, `Else`, `Responses`. Placeholders `{player}`, `{currency}`.
Responses: `Next`, `Condition`, `Requires`+`RefuseNext`, `Shop`, `Sell`, `StartQuest`, `TurnInQuest`+`FailNext`, `QuestTalk`, `Teach`+`PoorNext`/`FailNext`, `GiveItem`, `GiveCurrency` (`Repeatable`), `Action`.
`ctx`: Currency, ItemCount, HasItem, QuestState, CanTurnIn, ObjectiveDone, NeedsTalk, Race, Knows, SpellCount, SkillCount, Weapon, Data.

List: [NPC Index](../Indexes/NPC%20Index.html)
Related: [Quests](../Systems/Quests.html) · [Economy](../Systems/Economy.html) · [Inventory](../Systems/Inventory.html)
