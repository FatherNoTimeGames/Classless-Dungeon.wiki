[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]] > [[Skill List]]

# Skill List

This page catalogs all trainable Skills in **Classes Dungeon**. A "Skill" represents a character's foundational training in a specific weapon type, support stance, armor type, magic school, or utility discipline. Skills level up through active use in combat (or field use), grant specific combat benefits, and provide permanent `accumulated_skill_bonus` growth to linked stats. 

All skills in the game universally use a **70/30 primary/secondary stat split**. This ensures the growth engine is consistently fed by every playstyle, and guarantees that specialized archetypes naturally develop the secondary stats required to sustain their core mechanics (see [[Stat Math & Derived Values]]).

## Weapon Skills (Melee)
Melee weapon skills govern close-quarters physical tools and caster staves. They dictate auto-attack delivery, physical damage types (Slash, Pierce, Blunt), and stat scaling.

- **Sword**
  - **Scales:** 70 STR / 30 DEX
  - **Description:** Versatile melee (Slash/Pierce).
- **Axe**
  - **Scales:** 70 STR / 30 VIT
  - **Description:** Heavy melee (Slash/Blunt).
- **Club**
  - **Scales:** 70 STR / 30 WIS
  - **Description:** Bruiser melee (Blunt).
- **Dagger**
  - **Scales:** 70 DEX / 30 AGI
  - **Description:** Fast, precision melee (Pierce).
- **Polearm/Spear**
  - **Scales:** 70 DEX / 30 STR
  - **Description:** Reach melee (Pierce/Slash).
- **Whip**
  - **Scales:** 70 DEX / 30 LCK
  - **Description:** Mid-range melee (Slash). High utility and critical synergy. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Unarmed/Fists**
  - **Scales:** 70 STR / 30 AGI
  - **Description:** Baseline melee (Blunt). *(Inherent to all characters).*
- **Staff**
  - **Scales:** 70 WIS / 30 INT
  - **Description:** 2-Handed melee magic (Blunt/Magic).

## Weapon Skills (Ranged)
Ranged weapon skills govern projectiles and caster wands. 

- **Bow**
  - **Scales:** 70 DEX / 30 STR
  - **Description:** Sustained ranged (Pierce).
- **Crossbow**
  - **Scales:** 70 DEX / 30 AGI
  - **Description:** Burst ranged (Pierce).
- **Throwing**
  - **Scales:** 70 DEX / 30 LCK
  - **Description:** Ranged projectiles (Pierce/Blunt). High utility and critical synergy. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Wand**
  - **Scales:** 70 INT / 30 WIS
  - **Description:** 1-Handed ranged magic filler.

## Support Skills
Support skills govern *how* a weapon is wielded. They level up concurrently with the equipped Weapon Skill. Because 1-Handed users can equip a secondary support skill (like Shield or Fencer), the 2-Handed skill grants **1.5x the normal `accumulated_skill_bonus`** per level to balance the stat growth economy.

- **1-Handed**
  - **Scales:** 70 VIT / 30 AGI
  - **Description:** Levels when wielding any 1H weapon (including Unarmed). Reduces the Stamina cost of 1H martial abilities.
- **Shield**
  - **Scales:** 70 VIT / 30 STR
  - **Description:** Levels when wielding a Shield in the off-hand. Increases Block mitigation value and unlocks Shield-specific abilities.
- **Fencer**
  - **Scales:** 70 AGI / 30 DEX
  - **Description:** Levels when wielding a 1H weapon (or Unarmed) with an **empty** off-hand. Grants baseline Dodge and Crit bonuses, and unlocks mobility/parry abilities.
- **Dual Wield**
  - **Scales:** 70 DEX / 30 AGI
  - **Description:** Levels when wielding two 1H weapons. Grants guaranteed off-hand strikes but applies a scaling damage penalty per hit.
- **2-Handed**
  - **Scales:** 70 STR / 30 VIT
  - **Description:** Levels when wielding a 2H weapon. Multiplies base damage, increases AoE weapon ability radius, and generates extra Threat. Grants 1.5x normal skill growth.

## Armor Skills
Armor skills govern survivability, mitigation layers, and avoidance. All armor skills grant scaling Anti-Crit and feed the stat growth engine based on the physical demands of the armor type.

- **Heavy Armor**
  - **Scales:** 70 STR / 30 VIT
  - **Description:** Grants scaling Armor Rating (Physical Mitigation).
- **Medium Armor**
  - **Scales:** 70 VIT / 30 AGI
  - **Description:** Grants scaling Maximum Health.
- **Light Armor**
  - **Scales:** 70 AGI / 30 WIS
  - **Description:** Grants scaling Evasion (Bonus Dodge Chance).

## Magic Schools
Magic schools govern elemental damage, healing, buffs, debuffs, and summoning. Hybridization occurs when a player combines a magic school with a weapon or support skill.

- **Fire Magic**
  - **Scales:** 70 INT / 30 WIS
  - **Description:** Pure burst damage and DoTs.
- **Frost Magic**
  - **Scales:** 70 INT / 30 AGI
  - **Description:** Slows, crowd control, and damage. *(Design Note: Must include a 0-cast-time directional "Ice Slide" movement ability to facilitate kiting).*
- **Lightning Magic**
  - **Scales:** 70 INT / 30 LCK
  - **Description:** Volatile damage, chain effects, and shocks. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Light Magic**
  - **Scales:** 70 WIS / 30 INT
  - **Description:** Healing, buffs, and Light damage.
- **Nature Magic**
  - **Scales:** 70 WIS / 30 VIT
  - **Description:** Physical buffs, armor generation, and HoTs.
- **Shadow Magic**
  - **Scales:** 70 INT / 30 WIS
  - **Description:** Debuffs, afflictions, curses, and shadow damage.
- **Blood Magic**
  - **Scales:** 70 VIT / 30 WIS
  - **Description:** Lifesteal, sustain, health-as-a-resource mechanics, and DoTs (Bleeds). *(Design Note: Must include an ability that changes DoT damage scaling for Bleed to VIT for this skill).*
- **Dark Magic**
  - **Scales:** 70 INT / 30 VIT
  - **Description:** Summoning minions, bone armor, and soul manipulation.

## Utility Skills
Non-combat, tactical, or field-support skills that manipulate the battlefield, information, or party state outside of direct damage/mitigation.

- **Scout / Perception**
  - **Scales:** 70 DEX / 30 WIS
  - **Description:** Information gathering, enemy marking, and threat manipulation.
- **First Aid**
  - **Scales:** 70 WIS / 30 DEX
  - **Description:** Out-of-combat healing, applying bandages, and curing physical ailments.
- **Beast Taming**
  - **Scales:** 70 WIS / 30 AGI
  - **Description:** Taming, commanding, and synergizing with animal companions.
- **Stealth**
  - **Scales:** 70 AGI / 30 DEX
  - **Description:** Physical concealment, sneaking, backstabs, and trap disarming. (Distinct from the magical cloaking of Shadow Magic).