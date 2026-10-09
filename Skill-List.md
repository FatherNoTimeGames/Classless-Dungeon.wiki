[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]] > [[Skill List]]

# Skill List

This page catalogs all trainable Skills in **Classes Dungeon**. A "Skill" represents a character's foundational training in a specific weapon type, support stance, armor type, magic school, or utility discipline. Skills level up through active use in combat (or field use), grant specific combat benefits, and provide permanent `accumulated_skill_bonus` growth to linked stats. 

All skills in the game universally use a **70/30 primary/secondary stat split**. This ensures the growth engine is consistently fed by every playstyle, and guarantees that specialized archetypes naturally develop the secondary stats required to sustain their core mechanics (see [[Stat Math & Derived Values]]).

## Weapon Skills (Martial & Ranged)
Weapon skills govern the use of physical tools. They dictate auto-attack delivery, physical damage types (Slash, Pierce, Blunt), and stat scaling.

- **Sword:** Versatile melee (Slash/Pierce). Scales 70 STR / 30 DEX.
- **Axe:** Heavy melee (Slash/Blunt). Scales 70 STR / 30 VIT.
- **Club:** Bruiser melee (Blunt). Scales 70 STR / 30 WIS.
- **Dagger:** Fast, precision melee (Pierce). Scales 70 DEX / 30 AGI.
- **Polearm/Spear:** Reach melee (Pierce/Slash). Scales 70 DEX / 30 STR.
- **Bow:** Sustained ranged (Pierce). Scales 70 DEX / 30 STR.
- **Crossbow:** Burst ranged (Pierce). Scales 70 DEX / 30 AGI.
- **Unarmed/Fists:** Baseline melee (Blunt). Scales 70 STR / 30 AGI. *(Inherent to all characters).*

## Caster Weapons
Magic weapons provide auto-attacks and scaling for spellcasters.

- **Staff:** 2-Handed melee magic (Blunt/Magic). Scales 70 WIS / 30 INT.
- **Wand:** 1-Handed ranged magic filler. Scales 70 INT / 30 WIS.

## Support Skills
Support skills govern *how* a weapon is wielded. They level up concurrently with the equipped Weapon Skill. Because 1-Handed users can equip a secondary support skill (like Shield or Fencer), the 2-Handed skill grants **1.5x the normal `accumulated_skill_bonus`** per level to balance the stat growth economy.

- **1-Handed:** Levels when wielding any 1H weapon (including Unarmed). Scales 70 VIT / 30 AGI. Reduces the Stamina cost of 1H martial abilities.
- **Shield:** Levels when wielding a Shield in the off-hand. Scales 70 VIT / 30 STR. Increases Block mitigation value and unlocks Shield-specific abilities.
- **Fencer:** Levels when wielding a 1H weapon (or Unarmed) with an **empty** off-hand. Scales 70 AGI / 30 DEX. Grants baseline Dodge and Crit bonuses, and unlocks mobility/parry abilities.
- **Dual Wield:** Levels when wielding two 1H weapons. Scales 70 DEX / 30 AGI. Grants guaranteed off-hand strikes but applies a scaling damage penalty per hit.
- **2-Handed:** Levels when wielding a 2H weapon. Scales 70 STR / 30 VIT. Multiplies base damage, increases AoE weapon ability radius, and generates extra Threat. Grants 1.5x normal skill growth.

## Armor Skills
Armor skills govern survivability, mitigation layers, and avoidance. All armor skills grant scaling Anti-Crit and feed the stat growth engine based on the physical demands of the armor type.

- **Heavy Armor:** Grants scaling Armor Rating (Physical Mitigation). Scales 70 STR / 30 VIT.
- **Medium Armor:** Grants scaling Maximum Health. Scales 70 VIT / 30 AGI.
- **Light Armor:** Grants scaling Evasion (Bonus Dodge Chance). Scales 70 AGI / 30 WIS.

## Magic Schools
Magic schools govern elemental damage, healing, buffs, debuffs, and summoning. Hybridization occurs when a player combines a magic school with a weapon or support skill.

- **Fire Magic:** Pure burst damage and DoTs. Scales 70 INT / 30 WIS.
- **Frost Magic:** Slows, crowd control, and damage. Scales 70 INT / 30 AGI. *(Design Note: Must include a 0-cast-time directional "Ice Slide" movement ability to facilitate kiting).*
- **Lightning Magic:** Volatile damage, chain effects, and shocks. Scales 70 INT / 30 LCK. (Luck represents the volatile, unpredictable nature of lightning arcs and critical chain-reactions).
- **Light Magic:** Healing, buffs, and Light damage. Scales 70 WIS / 30 INT.
- **Nature/Earth Magic:** Physical buffs, armor generation, and HoTs. Scales 70 WIS / 30 VIT.
- **Shadow Magic:** Debuffs, shadow damage, and magical cloaking/invisibility. Scales 70 WIS / 30 INT.
- **Blood Magic:** Lifesteal, sustain, health-as-a-resource mechanics, and DoTs (Bleeds). Scales 70 VIT / 30 WIS. *(Design Note: Must include an ability that changes DoT damage scaling for Bleed to VIT for this skill).*
- **Dark Magic:** Summoning minions, bone armor, and soul manipulation. Scales 70 INT / 30 VIT. (Distinct from Fire's INT/WIS split; reflects the physical toll of necromancy and bone-crafting).

## Utility Skills
Non-combat, tactical, or field-support skills that manipulate the battlefield, information, or party state outside of direct damage/mitigation.

- **Scout / Perception:** Information gathering, enemy marking, and threat manipulation. Scales 70 DEX / 30 WIS.
- **First Aid:** Out-of-combat healing, applying bandages, and curing physical ailments. Scales 70 WIS / 30 DEX.
- **Beast Taming:** Taming, commanding, and synergizing with animal companions. Scales 70 WIS / 30 AGI.
- **Stealth:** Physical concealment, sneaking, backstabs, and shadowmelding. Scales 70 AGI / 30 DEX. (Distinct from the magical cloaking of Shadow Magic).