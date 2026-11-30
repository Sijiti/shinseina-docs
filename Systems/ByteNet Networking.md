---
title: ByteNet Networking
parent: Systems
nav_order: 1
tags: [shinseina, system, networking]
---
# ByteNet Networking

`ReplicatedStorage.Modules.Replication.ByteNet`. **The only networking layer** - never add RemoteEvents/RemoteFunctions. Only remotes left: chrono's and ByteNet's own `ByteNetReliable` / `ByteNetUnreliable`.

## Rules
- New packets go in `Modules.Packets.<Name>Packets` with `byteNet.defineNamespace`. See [Packet Index](../Indexes/Packet%20Index.html).
- Server: `packet.listen(function(data, player))`, `packet.sendTo(data, player)`. Client: `packet.send(data)`, `packet.listen(fn)`.
- **Packets that arrive before a listener exists are dropped** → startup data uses request packets (`requestCurrency`, `requestProfile`, `requestSlots`).
- Persistent listeners go in StarterPlayerScripts (can't be disconnected).
- Never pass `nil` to `unknown`; use `byteNet.optional(byteNet.unknown)`. Strings max 65535 bytes.
- Flushes on Heartbeat.
- Hardening: client messages > 16 KB dropped, ≤ 256 packets per message, reads/writes pcall'd.
- In listeners: cooldown check first, then `task.spawn` yielding work; ignore players whose `Parent ~= Players`.

`Modules.Replication.ClientProfile` (94) owns the client profile listeners (Customization, `RequestSlots(timeout)`).

Used by: [Combat Framework](../Systems/Combat%20Framework.html) · [Effects](../Systems/Effects.html) · [Dialog and NPCs](../Systems/Dialog%20and%20NPCs.html) · [Economy](../Systems/Economy.html) · [Inventory](../Systems/Inventory.html) · [Menu and Spawn Flow](../Systems/Menu%20and%20Spawn%20Flow.html) · [Command Console](../Systems/Command%20Console.html) · [Debug Tools](../Systems/Debug%20Tools.html)
