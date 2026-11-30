---
title: Player List
parent: Systems
nav_order: 17
tags: [shinseina, system, ui]
---
# Player List

`StarterGui.PlayerListGui.PlayerListClient` (650)
- Top-right, under the top bar. Character names (username on hover), only for `workspace.Entities`. Tab toggles. Hidden while PlayGui/CustomizationGui is enabled.
- Row click → `ActionMenu` (Add Friend/Unfriend, Inspect, Block), auto-sized.
- **Exit** button left of the list, hidden while `InCombat` ([Combat Tag](../Systems/Combat%20Tag.html)) → `MenuPackets.exitToMenu` ([Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html)).
- Friend state: `IsFriendsWithAsync`; blocked: `GetCore("GetBlockedUserIds")`, live core events.
- Fake rows: StringValues in `ReplicatedStorage.FakePlayers` (`fakePlayer` command, `Relation` attribute).
- Configuration: MaxVisibleRows, HoverTransparency, MenuHoverTransparency, FriendColor 164,221,212, BlockedColor 219,132,132.

Related: [HUD](../Systems/HUD.html) · [Command Index](../Indexes/Command%20Index.html)
