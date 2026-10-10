[[Home]] > [[Classless Characters]] > [[Resources: Stamina & Mana]]

# Resources: Stamina & Mana

This page details the dual-resource system used to fuel abilities in **Classless Dungeon**. Core combat simulation rules for resource checks live in [[RTwP Combat Core]].

## Stamina

Stamina functions as a fast-cycling utility pool for physical and martial abilities.

- **Base Capacity:** 100. Stamina is intentionally flat and rarely increased by gear or stats.
- **Regeneration:** Fast base regeneration rate. It is not governed by a core stat.
- **Usage:** Consumed by martial abilities that explicitly cost Stamina.
- **Auto-Attacks:** Auto-attacks cost 0 Stamina.
- **Defense Actions:** Dodge, parry, and block do not cost Stamina unless an ability explicitly says so.
- **Gear and Statuses:** Equipment, skills, or status effects may modify Stamina costs, Stamina regeneration, or Stamina penalties where explicitly authored.
- **Stat Governance:** No core stat governs Stamina capacity or regeneration by default. Modifications come only from explicit gear, skills, or status effects.

## Mana

Mana is the deep reserve required for spellcasting and magical manipulation.

- **Maximum Mana:** Scales primarily with **INT** (Intellect). Characters who rely on large burst spells, expensive AoEs, or deep magical reserves benefit most from INT.
- **Mana Regeneration:** Scales primarily with **WIS** (Wisdom). Characters who rely on sustained healing, continuous buffing, frequent debuffing, or long magical uptime benefit most from WIS.
- **Usage:** Consumed by spells, magical buffs, magical debuffs, healing magic, and other explicitly mana-cost abilities.
- **Regeneration Pace:** Mana regenerates more slowly than Stamina.
- **Modifier Support:** Maximum Mana and regeneration can be modified by gear, skills, or status effects where specified.
- **Restoration:** Mana may be restored by items, skills, or status effects where explicitly authored.

## Hybrid Resource Ideas

To support emergent hybrid builds without creating a messy third resource pool, hybrid abilities may eventually use cross-resource scaling.

One possible future pattern is **Stamina-to-Mana Drain**:

- An ability costs Stamina to execute.
- Its damage or efficacy scales from the character's Maximum Mana pool.
- It temporarily drains a portion of that Max Mana when used.

This could enable martial-magical hybrid builds, such as Spellblades or Paladins, to leverage both resource architectures simultaneously.

**Status: Deferred / not V1.** This is a future design candidate, likely closer to alpha or beta than any prototype version. If implemented later, it must be explicit, inspectable, and clearly shown in tooltips and the combat log.