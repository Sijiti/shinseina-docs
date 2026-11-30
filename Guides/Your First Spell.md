---
title: Your First Spell
parent: Guides
nav_order: 2
tags: [shinseina, guide, beginner]
---
# Your First Spell

You will make a new spell by copying one that already works, then changing it a little at a time. This is how most game content gets made. You never start from an empty script.

You need Roblox Studio open on the Shinseina place, and about 30 minutes. No scripting knowledge is required for steps 1 to 5. Step 6 is a small code change.

If you get stuck, jump to "When something breaks" at the bottom.

## Before you start

- Work in Edit mode, not while the game is running. If the Play button is highlighted or the game is running, press Stop first.
- Two house rules: write names in camelCase for variables (`manaCost`, not `ManaCost` or `mana_cost`), and don't write comments in code.
- Save often. `Ctrl+S`.

## Step 1: Find a spell to copy

1. Open the Explorer window (View tab, then Explorer).
2. Go to `ReplicatedStorage`, then `Skills`, then `Spells`.
3. Each ModuleScript in there is one spell. Pick one that does something close to what you want. A fireball spell is a good start.

Write down its name. Below it is called `Ignis`, but use whatever you picked.

## Step 2: Copy it

1. Click the spell in the Explorer.
2. Press `Ctrl+D`. Studio makes a copy next to it.
3. Rename the copy. Click it, press `F2`, type `emberShot`, press Enter.

If the spell has a `Configuration` folder inside it, the copy takes that along. Good, that is what you want.

The game finds spells in this folder on its own, so there is nothing to register.

## Step 3: Change the name inside the script

The spell's name is written inside the script too, and it has to match the name you gave the copy.

1. Double-click your copy to open it.
2. Look near the top for a line that looks like `combat.CreateSkill("Ignis")`.
3. Change the text in quotes to your new name, exactly as you typed it in step 2: `combat.CreateSkill("emberShot")`.

Two spells with the same name will fight each other. If you skip this step, the original spell may stop working.

## Step 4: Change the numbers

Numbers you can tune sit in a `Configuration` folder inside the spell, as NumberValue objects.

1. Expand your copy in the Explorer and open `Configuration`.
2. Click a value, for example one named `damage` or `cooldown`. The Properties window shows a `Value` field.
3. Change it. Make damage bigger so you can feel the difference. Make cooldown shorter.

If a value you want isn't there, don't add it yet. Pick another number to change.

## Step 5: Try it in the game

1. Press Play.
2. Click the Play button on the menu and create a character. Use a name from the name list. A made-up name or a bad value can kick you out of the game.
3. Your new spell isn't given to players yet, so grant it. The easiest way is the console. Press `F2` to open it and look for the command that gives an ability. `help` lists commands.
4. Cast it. Does it hit harder? Does the cooldown feel different?
5. Press Stop.

Studio wipes your test character when you stop. You will make a new one each time. That is normal.

If the spell works and feels different, you've made content. Everything after this is making it more yours.

## Step 6: Change one line of code

Pick something small and safe, like making the spell cost more mana.

1. Open your copy and look for a line with `SpendResource` and `"Mana"`.
2. Change the number next to it.
3. Better: move that number into the `Configuration` folder so you can change it without opening the script. In the Explorer, right-click `Configuration`, Insert Object, `NumberValue`. Name it `manaCost`, set its Value.
4. In the script, replace the hard-coded number with `configuration.manaCost.Value`. Look at how the script reads its other values and copy that pattern. It may use a different variable name than `configuration`.
5. Test again like in step 5. Watch the mana bar.

## Step 7: Give it a look

Every spell has an effect: the particles, glow and sound. They run only on the player's screen, never on the server.

1. Go to `ReplicatedStorage`, `Assets`, `Effects`.
2. Find the effect your original spell uses, copy it with `Ctrl+D` and rename it.
3. Open the copy and change colors or particle settings in the Properties window.
4. In your spell's script, find where it starts the effect and change the name to your effect's name.

This is also where a spell most often breaks, so test right after.

## Making a weapon the same way

Same idea. Copy, rename, change numbers.

1. Open `ReplicatedStorage.Modules.Combat.WeaponData`.
2. Find an existing weapon of the type you want (Dagger, Sword, Axe). Copy its whole entry and paste it below.
3. Change the name and the numbers.
4. Copy the weapon's tool model in the Explorer as well, and rename it to match.
5. You'll need a `SellPrice`. Without it the shop can't buy or sell the weapon.

## Making an outfit the same way

Outfits live in `ReplicatedStorage.Assets.Outfits` and in `Modules.Combat.OutfitData`. Copy an existing one in both places. If you want clothes from the Roblox catalog, the catalog ID won't work directly. Ask someone who has done this before, or see the longer [Content Creation Guide](../Guides/Content%20Creation%20Guide.html).

## When something breaks

| What you see | Likely cause |
|---|---|
| Spell doesn't show up or can't be cast | The name in the script (step 3) doesn't match the copy's name, or you didn't grant it |
| Red text in the Output window | Click it. It names the script and line. Check for a missing quote or a typo in a name |
| The original spell stopped working | You renamed the original by accident, or changed its script instead of the copy |
| Nothing visible happens | The effect name in the script doesn't match an effect in `Assets.Effects` |
| Everything is broken | Press `Ctrl+Z` until it works again. Studio remembers your changes |

Open the Output window (View tab, then Output) every time you test. Errors show up there, and most mistakes explain themselves.

## Next

- [Content Creation Guide](../Guides/Content%20Creation%20Guide.html) covers skills, spells, weapons and outfits in more detail.
- [Skills and Statuses](../Systems/Skills%20and%20Statuses.html) explains what the skill fields do.
- Change one thing at a time. If you change five things and it breaks, you won't know which one did it.
