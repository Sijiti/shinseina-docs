---
title: Effects
parent: Systems
nav_order: 10
tags: [shinseina, system, networking, visuals]
---
# Effects

`Modules.Replication.EffectModule` (460) + `EffectSchemas` (typed schemas, add an entry to type an effect). Packets: `EffectPackets`.
- Effect modules: `ReplicatedStorage.Assets.Effects.<Name>` with `OnStart(...)`.
- Run: `effectModule.new(module, args):Start()`. Default culling 250 studs; `Mode = "Exclude"` + `Start(player)` = everyone else.
- Effects folder: `workspace:WaitForChild("Effects")`. Server-side `EffectsSetup` script.
- Server never makes visuals itself; server parts only for gameplay (e.g. Murus collision).
- Helpers: `PartCache`, `ParticleUtilities`, `CameraShakeModule`, `SoundModule`, `ColorUtilities`.

List: [Effect Index](../Indexes/Effect%20Index.html)
Related: [ByteNet Networking](../Systems/ByteNet%20Networking.html) · [Projectiles](../Systems/Projectiles.html) · [Skills and Statuses](../Systems/Skills%20and%20Statuses.html)
