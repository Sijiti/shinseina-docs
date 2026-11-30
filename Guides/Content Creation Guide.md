---
title: Content Creation Guide
parent: Guides
nav_order: 1
tags: [shinseina, guide]
---
# Content Creation Guide

How to add skills, spells, weapons and outfits. Built from the system notes (Studio was not connected when written), so **copy a similar existing skill as your starting point and check names against it**.

## Rules for all content
- camelCase, no comments in code.
- Tunable numbers go in a `Configuration` folder (NumberValues) next to the skill, never hard-coded in separate data scripts.
- Networking is ByteNet only. New packets go in `ReplicatedStorage.Modules.Packets.<Name>Packets` (see [ByteNet Networking](../Systems/ByteNet%20Networking.html)).
- Visuals are client-only. The server sends an Effect; it never clones particles, plays sounds or tweens transparency.
- Edit in Edit mode. Playtest after changes (skip for one-value tweaks). Delete temp test scripts afterwards.
- Never touch the Kappa skill or effect.
- Animation ids stay empty until you publish the animation.

## 1. Skill (regular ability)
1. Pick the closest existing skill in `ReplicatedStorage.Skills.Regular` (see [Skill Index](../Indexes/Skill%20Index.html)). Melee: Punch, HeavyPunch. Movement: Dash. Duplicate it and rename.
2. Skills are created with `combat.CreateSkill("Name")` and auto-register from `Skills.Regular`.
3. Set the fields you need:
   - `BlockedByTags` / `RequiredTags`: status tags that stop or allow the skill. Incapacitated = Stun, Ragdoll, Knocked, Fear, Carried, Grabbing, Talking. Busy = Carried, Grabbing, Attacking, HeavyPunch, Talking. Guarding = Block, Manashield.
   - `MutualExclusives`: skills that cannot run together.
   - `CheckOthersActive`: blocked while other skills are active. `CheckedByOthers`: blocks other skills while this runs.
   - `CheckClientState` + `AssumeStart`: client prediction, no round-trip delay.
   - `ParamValidators`: validate anything the client sends.
   - `AllowsMovement`, `CooldownOnCancel`.
4. Logic lives in `OnStartServer`. The skill ends automatically when it returns.
5. Cooldowns: `PlanCooldown` then `ApplyCooldown`.
6. Damage: `DamageModule.Apply(attacker, target, {Damage, Stun, Ragdoll, Knockback = {MaxForce, Speed, Duration, Direction}, Blockable, Blockbreak, DrainResource})`. Healing: `HealModule.Apply(character, amount)`.
7. Hits: melee uses `HitboxModule` (lag-compensated), ranged uses `ProjectileModule`.
8. Visuals: add `ReplicatedStorage.Assets.Effects.<Name>` with `OnStart(...)`. Trigger via `effectModule.new(module, args):Start()`. Add an entry in `EffectModule.EffectSchemas` to type its args. Default cull range is 250 studs; `Mode = "Exclude"` + `Start(player)` sends to everyone except that player.
9. Input: add the key in `StarterCharacterScripts.InputHandler` (taken: M1, R, F block, V carry, Q dash).
10. Grant it to players: `actions.ObtainSkill(profile, character, "Name")` in `ServerScriptService.Scripts.PlayerHandler`, or let players learn it (see Teaching below).

## 2. Spell
Same as a skill, but the file goes in `ReplicatedStorage.Skills.Spells` and it uses the spell system (`SpellModule`, `SpellGui`).
- **Pattern**: in the design doc, "Spell [96324]" means `Pattern = "96324"`.
- **Mana**: use `SpendResource("Mana", amount)`; continuous cost via `SetResourceDrain`. Mana profile is in `Modules.Combat.ResourceData`.
- **Temperature** (fire/ice spells): `AddResource("Temperature", n)`. 0 = freeze, 100 = burn, resets to 50 at the limits, drifts back at 1/s. `TemperatureService` applies Burn/Freeze.
- **Projectile spells**: `ProjectileModule` motions are Linear, Wave, Bezier, Homing; chain with `Sequence`; behaviours Pierce, Bounce, Stick, Split, `ResetHits`. Visuals go in `Assets.Effects.Projectile`; pooled parts need an anchored template (`PartCache`). Examples: Ignis, Glacies, Lux.
- **New status** (Burn-like): `combat.CreateStatusEffect` in `Skills.Debuffs` or `Skills.Buffs`. Give it a tag (Incapacitated/Busy/Guarding) if it should block skills. For on/off visuals, send the effect on start and again from the status Janitor with `Cull = false` (see `Effects.Burn`, `Effects.Freeze`).

### Teaching it to players
- Dialog NPC response: `Teach = {Ability = "Name", Category = "Spell" or "Skill", Price = {Currency = n, Items = {Herb = 3}}}` with `PoorNext` / `FailNext`. Hidden once known.
- Or in code: `InventoryModule.GiveAbility(character, name, "Spell" or "Skill")` (saved to `profile.Data.Inventory`).
- Test with the console: see [Command Index](../Indexes/Command%20Index.html).

### Skill/spell checklist
- [ ] Config values in a `Configuration` folder
- [ ] Server validates everything the client sends
- [ ] Effect added (and schema entry)
- [ ] Added to input / granted or teachable
- [ ] Added to [Skill Index](../Indexes/Skill%20Index.html)
- [ ] Playtested: cast, cooldown, stun cancel, death mid-cast

## 3. Weapon
Data lives in `ReplicatedStorage.Modules.Combat.WeaponData`.
1. **Type** (Axe, Dagger, Sword): per-type MaxCombo, ComboResetTime, Cooldown, HitboxSize/Offset, movement animations, BlockAnimation. Hit defaults: Windup 0.29, HitboxTime 0.1, Stun 0.35. A new type means a new type entry plus animations.
2. **Weapon entry**: add next to Iron Dagger, Black Sword, Orcish Sword, Ice Axe. It needs a `SellPrice` (used for shops and trade-in).
3. **Tool template**: put the tool model in `ReplicatedStorage.Assets` where the existing weapons are (copy an existing weapon tool and its back model).
4. **Animations**: `ReplicatedStorage.Animations.<Folder>`; edit on `Workspace.WeaponRig`, saves in `ServerStorage.RBX_ANIMSAVES.WeaponRig`. Publish the animation and paste the id.
5. **Special attack**: a skill (like `HeavySwing`, `BlackSwordCritical`), set as the weapon's M2 ability. Base M1 combo is the `Weapon` skill.
6. **Trail**: `WeaponTrail` module and effect.
7. **Give/remove**: `InventoryModule.GiveWeapon(...)` / `RemoveWeapon(player)` (removes tools, back model, M2 ability, sets `Data.Weapon = ""`).
8. **Sell it**: shop entry `{Weapon = "Iron Dagger", Price = 50}` in the NPC's dialog `Shop` table. Keep price at or above `SellPrice` to avoid money loops. Buying trades in the current weapon (price minus its SellPrice).
9. Players are locked to a base class (Dagger, Sword, Fist, Spear, Mage), so check the weapon type fits.

### Weapon checklist
- [ ] Entry in WeaponData with SellPrice
- [ ] Tool + back model
- [ ] Animations published and ids set
- [ ] Shop entry, price at or above SellPrice
- [ ] Equip, M1 combo, M2, block, unequip, buy, sell, trade-in tested

## 4. Outfit
Outfits live in `ReplicatedStorage.Assets.Outfits` and `Modules.Combat.OutfitData` (`HealthRegen` also reads OutfitData).
1. Build or pick the outfit model in `Assets.Outfits`.
2. **Clothing from the catalog**: catalog ids will not work directly. Convert them to template ids with `game:GetObjects("rbxassetid://<id>")` and use the texture id on the returned Shirt/Pants/accessory.
3. Add an entry in `OutfitData` mirroring an existing one.
4. Appearance is applied by `Modules.Character.AppearanceModule` (race, skin, hair, face, outfit).
5. Test: apply it on a spawned character (console `outfit` command, see [Command Index](../Indexes/Command%20Index.html)) and check on at least two races.
6. Remember heads stay at 0.001 transparency on purpose (R6 clothing quality).

## 5. Selling and quest rewards
- Consumable items: add to `Modules.Items.ItemData`, template in `Assets.Items` (see [Item Index](../Indexes/Item%20Index.html)).
- Shops: `{Item = "Herb", Price = 5}` or `{Weapon = "...", Price = n}`.
- Quest rewards: `Rewards = {Currency, Items}` in `QuestService.Quests.<Id>`.

## Testing recipe
1. Edit mode, make the change, start Play.
2. Click Play on `PlayGui`, finish customization (valid names only, invalid values kick you).
3. Grant the content (console command or a temp server Script calling `ObtainSkill` / `GiveWeapon`).
4. Run it, check cooldown, stun/death cancel, resource cost, hit detection.
5. Studio wipes the profile when Play ends. Multiplayer visuals need a 2-player test.

Related: [Skills and Statuses](../Systems/Skills%20and%20Statuses.html) · [Weapons](../Systems/Weapons.html) · [Character and Appearance](../Systems/Character%20and%20Appearance.html) · [Projectiles](../Systems/Projectiles.html) · [Effects](../Systems/Effects.html) · [Economy](../Systems/Economy.html)
