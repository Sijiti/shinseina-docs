---
title: Quests
parent: Systems
nav_order: 20
tags: [shinseina, system, world]
---
# Quests

`ServerScriptService.Modules.QuestService` (225) + `Quests.<Id>`; stored in `profile.Data.Quests`.
Objectives: `{Type = "Talk", Npc}` (done via `QuestTalk` response or `OnClick = true`), `{Type = "Bring", Item, Amount}`. Rewards: Currency, Items, Reputation.

## Quests
| Id | Name | Objectives | Rewards |
|---|---|---|---|
| HerbGathering | Herb Gathering | Talk to Merchant, bring 3 Herb | 75 currency, 1 reputation |

Related: [Dialog and NPCs](../Systems/Dialog%20and%20NPCs.html) · [Economy](../Systems/Economy.html) · [NPC Index](../Indexes/NPC%20Index.html) · [Command Index](../Indexes/Command%20Index.html) (quest)
