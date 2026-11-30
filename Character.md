---
title: Character
parent: API Reference
nav_order: 2
---
# Character

`CombatModule.character`. A wrapper around a `Model` with a Humanoid. It owns the character's skills, statuses and resources. Get one with `character.GetCharacterFromInstance(model)`.

Resource functions that change values are **server only**; calling them on the client errors.

## Lookup

| Function | Returns | What it does |
|---|---|---|
| `character.GetCharacterFromInstance(instance)` | wrapped character or nil | Finds the wrapper for a model. |
| `character.GetLocalCharacter()` | wrapped character or nil | The local player's wrapper (client). |
| `character.GetCharacterMap()` | table | Frozen copy of every instance → wrapper. |
| `character:Destroy()` / `:IsDestroyed()` | / boolean | Tears the wrapper down / tells whether it is gone. |

## Damage and properties

| Function | What it does |
|---|---|
| `:TakeDamage(container)` | Applies a damage container (server only). Runs the status modifiers. |
| `:PredictDamage(container)` | Previews the result without applying (server only). |
| `:SetDefaultProps(props)` / `:GetDefaultProps()` | Base Humanoid values (walk speed and so on). |
| `:GetAppliedProps()` | The values currently on the Humanoid after statuses. |

## Resources (Mana, Temperature)

| Function | What it does |
|---|---|
| `:CreateResource(name, config)` / `:RemoveResource(name)` | Adds or removes a resource. |
| `:GetResource(name)` | Current value (nil if the character has no such resource). |
| `:GetResourceMax(name)` / `:GetResourceRatio(name)` | Maximum and current / maximum. |
| `:GetResourceNames()` | List of resource names. |
| `:HasResource(name, amount)` | True if the value is at least `amount`. |
| `:CanAffordResources(costs)` | True if every entry of `{Mana = 20}` is covered. |
| `:SpendResource(name, amount)` / `:SpendResources(costs)` | Subtracts, returns whether it worked. |
| `:AddResource(name, amount, reason)` | Adds (clamped to max). |
| `:SetResource(name, value)` / `:SetResourceMax(name, max)` | Sets directly. |
| `:DrainResource(name, amount)` | Removes an amount as a drain effect. |
| `:SetResourceRegen(name, rate, delay)` | Regeneration per second after a delay. |
| `:SetResourceDrain(name, source, rate)` | Constant drain from a named source. |
| `:SetResourceDrift(name, source, target, rate, priority)` | Moves the value toward `target` at `rate`. Temperature uses it to drift to 50. |
| `:ClearResourceDrift(name, source)` / `:GetResourceDrift(name)` | Removes / reads the drift. |
| `:NotifyInsufficientResources(costs)` | Shows the "not enough" feedback for the missing ones. |

## Status effects and tags

| Function | What it does |
|---|---|
| `:GetAllStatusEffects()` / `:GetAllActiveStatusEffects()` | Every status, or only the active ones. |
| `:GetAllStatusEffectsOfType(constructor)` / `:GetAllActiveStatusEffectsOfType(constructor)` | Filter by status class. |
| `:HasStatusEffects(constructors)` | True if any of the given statuses is active. |
| `:GetActiveStatusEffectsWithTag(tag)` | Active statuses carrying a tag. |
| `:HasTag(tag)` | True if an active status has the tag (Stun, Busy, Guarding and so on). |
| `:GetActiveTags()` | Table of tag → count. |

## Skills

| Function | What it does |
|---|---|
| `:GetSkills()` | All skills. |
| `:GetAllActiveSkills()` | Skills that are currently running. |
| `:GetSkillFromString(name)` / `:GetSkillFromConstructor(class)` | Look one up. |
| `:GetSkillsDerivedFrom(class)` | Skills that extend a base skill. |

Events: `SkillAdded` (signal).