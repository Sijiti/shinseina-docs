---
title: Home
nav_order: 1
tags: [shinseina, moc]
---
# Shinseina

Roblox combat / parkour RPG, PC only. placeId `91016129518167`, universe `9978034268`.
Snapshot from Studio on 2026-11-29: **414 scripts, ~58,700 lines**.

Open the canvas for the visual map.

Looking for functions? See the [API Reference](api/).

## Core combat
- [Combat Framework](Systems/Combat%20Framework.html) - CombatModule: characters, skills, statuses, client prediction
- [Skills and Statuses](Systems/Skills%20and%20Statuses.html) - how skills/statuses are written, tags, cooldowns
- [Damage and Healing](Systems/Damage%20and%20Healing.html) - DamageModule, HealModule, Antiheal
- [Hitboxes](Systems/Hitboxes.html) - lag-compensated via chrono
- [Projectiles](Systems/Projectiles.html) - server sim + client visuals
- [Resources](Systems/Resources.html) - Mana, Temperature (+ TemperatureService)
- [Combat Tag](Systems/Combat%20Tag.html) - in-combat state
- [Weapons](Systems/Weapons.html) - WeaponData types and weapons

## Movement and input
- [Parkour](Systems/Parkour.html) - ParkourController state machine
- [Input and Camera](Systems/Input%20and%20Camera.html) - InputHandler, CameraController, Animate

## Networking and visuals
- [ByteNet Networking](Systems/ByteNet%20Networking.html) - the only networking layer
- [Effects](Systems/Effects.html) - client-only visuals via EffectModule

## Player and data
- [Profiles and Data](Systems/Profiles%20and%20Data.html) - ProfileService, PlayerHandler, lives, wipe
- [Menu and Spawn Flow](Systems/Menu%20and%20Spawn%20Flow.html) - PlayGui, customization, exit to menu
- [Character and Appearance](Systems/Character%20and%20Appearance.html) - races, names, outfits, emotes, animations
- [Inventory](Systems/Inventory.html) - abilities, weapons, hotbar slots

## World and NPCs
- [Dialog and NPCs](Systems/Dialog%20and%20NPCs.html) - server-authoritative dialog
- [Quests](Systems/Quests.html) - QuestService
- [Economy](Systems/Economy.html) - items, currency, shops, reputation

## UI
- [HUD](Systems/HUD.html) - MainGui
- [Player List](Systems/Player%20List.html) - PlayerListGui + Exit button

## Tools
- [Command Console](Systems/Command%20Console.html) - F2 admin console
- [Debug Tools](Systems/Debug%20Tools.html) - DebugController / DebugHandler
- [Server Utilities](Systems/Server%20Utilities.html) - anticheat, collisions, regen, ownership

## Indexes
- [Skill Index](Indexes/Skill%20Index.html) · [Status Index](Indexes/Status%20Index.html) · [Effect Index](Indexes/Effect%20Index.html) · [Packet Index](Indexes/Packet%20Index.html) · [Command Index](Indexes/Command%20Index.html) · [Item Index](Indexes/Item%20Index.html) · [NPC Index](Indexes/NPC%20Index.html)

## Reference
- [Conventions](Conventions.html) - code and design rules
- [Design Doc](Design%20Doc.html) - classes, spells, mechanics
- Hierarchy: [ReplicatedStorage](Hierarchy/ReplicatedStorage.html) · [ServerScriptService](Hierarchy/ServerScriptService.html) · [StarterPlayer](Hierarchy/StarterPlayer.html) · [StarterGui](Hierarchy/StarterGui.html) · [Workspace](Hierarchy/Workspace.html)
