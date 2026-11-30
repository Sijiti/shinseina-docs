---
title: Command Console
parent: Systems
nav_order: 5
tags: [shinseina, system, tools]
---
# Command Console

F2 admin console (Cmdr-style). **Always called the command console.**
- Library: `ServerScriptService.Scripts.CommandsSetup.CommandsServer` (client `ReplicatedStorage.CommandsClient` at runtime). GUI `StarterGui.Commands`.
- Definitions: `CommandsSetup.Commands` (`<Name>` + `<Name>Server`), helpers `CommandHelpers` (`Resolve`, `GetUsername`).
- Custom types: `CommandsSetup.Types` (character, target, banDuration, race, weapon, resource, status, outfit, skill, spell, face, gender, item, emote, fakeRelation).
- Admins: `Hooks.Permissions`.
- Network: `CommandPackets` (`runCommand` → `commandResult`, `commandEvent`). 4 running commands per player, 10k input limit, responses truncated to 60k.
- Client effects: `context:SendEvent(...)` → `StarterPlayerScripts.CommandsSetup` `HandleEvent` (+ `Spectate` module).
- `ServerScriptService.Scripts.ChatCommands` (40): chat "mb/sorry <name>" → `mb` command; `ChatPackets.systemMessage`, client `ChatFeedbackController`.

List: [Command Index](../Indexes/Command%20Index.html)
Related: [ByteNet Networking](../Systems/ByteNet%20Networking.html) · [Debug Tools](../Systems/Debug%20Tools.html)
