[[Home]] > [[Resources]]

# Resources

This page details the dual-resource system used to fuel abilities in **Classless Dungeon**. Core combat simulation rules for resource checks live in [[Combat Overview]].

## Dual Resource System

The resource framework is extensible. Stamina and Mana are the initial types; additional types can be supported later. Hybrid abilities may later use both resources, with costs authored per ability.

### Resource Checks

- Abilities declare each required resource type and cost.
- Insufficient resources block the action.
- Communicate insufficiency through UI, audio, and the combat log.

## Stamina Authoring Rules

- **Base capacity:** 100; intentionally flat and rarely increased by stats or gear.
- **Regeneration:** Fast, after a short delay; faster than Mana. No core stat governs the baseline capacity or regeneration.
- **Costs:** Physical/martial abilities consume Stamina only when they declare a cost.
- **Free baseline actions:** Auto-attacks, dodge, parry, and block cost 0 unless an ability explicitly says otherwise.
- **Modifiers:** Explicit gear, skills, and statuses can modify capacity, costs, regeneration, and penalties. Equipment can impose extra costs or regeneration penalties.

## Mana Authoring Rules

- **Maximum Mana:** Governed primarily by INT. Larger reserves support burst spells, expensive AoEs, and deep magical expenditure.
- **Regeneration:** Governed primarily by WIS and slower than Stamina. Supports sustained healing, buffs, debuffs, and casting uptime.
- **Costs:** Spells, magical buffs/debuffs, healing magic, and other actions explicitly authored to spend Mana.
- **Modifiers:** Gear, skills, and statuses may change maximum Mana and regeneration.
- **Restoration:** Items, skills, and statuses can explicitly restore Mana.
- **Formulas:** See [[Derived Stats]].

## Hybrid Resource Ideas

To support emergent hybrid builds without creating a messy third resource pool, hybrid abilities may eventually use cross-resource scaling.

One possible future pattern is **Stamina-to-Mana Drain**:

- An ability costs Stamina to execute.
- Its damage or efficacy scales from the character's Maximum Mana pool.
- It temporarily drains a portion of that Max Mana when used.

This could enable martial-magical hybrid builds, such as Spellblades or Paladins, to leverage both resource architectures simultaneously.

**Status: Deferred / not V1.** This is a future design candidate, likely closer to alpha or beta than any prototype version. If implemented later, it must be explicit, inspectable, and clearly shown in tooltips and the combat log.
