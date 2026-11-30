---
title: QuestService
parent: API Reference
nav_order: 12
---
# QuestService

`ServerScriptService.Modules.QuestService`. Quests are modules in `QuestService.Quests.<Id>`; progress is in `profile.Data.Quests`.

{% raw %}
A quest module: `Objectives = {{Type = "Talk", Npc = "..."}, {Type = "Bring", Item = "Herb", Amount = 3}}`, `Rewards = {Currency = ..., Items = {...}}`.
{% endraw %}

| Function | Returns | What it does |
|---|---|---|
| `GetQuest(id)` | quest or nil | Loads the quest definition. |
| `GetState(player, id)` | string or nil | The player's state for it (for example `"Active"`). |
| `Start(player, id)` | boolean | Starts the quest. |
| `IsObjectiveDone(player, id, index)` | boolean | One objective is complete (only while Active). |
| `CanTurnIn(player, id)` | boolean | Active and every objective is done. |
| `TurnIn(player, id)` | boolean, reason | Completes and pays the rewards. Returns `false, "NotDone"` if not ready. |
| `NeedsTalk(player, id, npcName)` | boolean | A Talk objective for this NPC is still open. |
| `CompleteTalk(player, id, npcName)` | boolean | Marks the Talk objective done. |
| `OnTalk(player, npcName)` | nothing | Call when a player talks to an NPC (completes `OnClick` objectives). |
| `Reset(player, id)` | boolean | Clears the quest record. |