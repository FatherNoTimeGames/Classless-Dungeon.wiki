[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]] > [[Skill List]]

# Skill List

This page catalogs all trainable Skills in **Classless Dungeon**. A "Skill" represents a character's foundational training in a specific weapon type, support stance, armor type, magic school, or utility discipline. Skills level up through active use in combat (or field use), grant specific combat benefits, and provide permanent `accumulated_skill_bonus` growth to linked stats.

All skills universally use a **70/30 primary/secondary split**. For weapon skills, this split serves a dual purpose: it is the skill's canonical **Growth Split** (feeding `accumulated_skill_bonus`), and it is the **default Damage Scaling profile** for that weapon type's items. Most weapons of a type should follow that default profile. Individual weapon items may deviate, but deviations should be rare so the weapon type remains readable and the growth formula continues to support the intended archetype.

For non-weapon skills (armor, support, magic, utility), the split is purely the Growth Split. Damage scaling for spells is authored per ability. (See [[Stat Math & Derived Values]] and [[Weapon Data Model]].)

## Weapon Skills (Melee)
Melee weapon skills govern close-quarters physical tools and caster staves. They dictate auto-attack delivery, physical damage types (Slash, Pierce, Blunt), and stat scaling.

- **Sword**
  - **Split:** 70 STR / 30 DEX
  - **Description:** Versatile melee (Slash/Pierce).
- **Axe**
  - **Split:** 70 STR / 30 VIT
  - **Description:** Heavy melee (Slash/Blunt).
- **Club**
  - **Split:** 70 STR / 30 WIS
  - **Description:** Bruiser melee (Blunt).
- **Dagger**
  - **Split:** 70 DEX / 30 AGI
  - **Description:** Fast, precision melee (Pierce).
- **Polearm/Spear**
  - **Split:** 70 DEX / 30 STR
  - **Description:** Reach melee (Pierce/Slash).
- **Whip**
  - **Split:** 70 DEX / 30 LCK
  - **Description:** Mid-range melee (Slash). High utility and critical synergy. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Unarmed/Fists**
  - **Split:** 70 STR / 30 AGI
  - **Description:** Baseline melee (Blunt). *(Inherent to all characters).*
- **Staff**
  - **Split:** 70 WIS / 30 INT
  - **Description:** 2-Handed melee magic (Blunt/Magic).

## Weapon Skills (Ranged)
Ranged weapon skills govern projectiles and caster wands.

- **Bow**
  - **Split:** 70 DEX / 30 STR
  - **Description:** Sustained ranged (Pierce).
- **Crossbow**
  - **Split:** 70 DEX / 30 AGI
  - **Description:** Burst ranged (Pierce).
- **Throwing**
  - **Split:** 70 DEX / 30 LCK
  - **Description:** Ranged projectiles (Pierce/Blunt). High utility and critical synergy. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Wand**
  - **Split:** 70 INT / 30 WIS
  - **Description:** 1-Handed ranged magic filler. Auto-attack damage is 100% Magic.

## Support Skills
Support skills govern *how* a weapon is wielded. They level up concurrently with the equipped Weapon Skill. Because 1-Handed users can equip a secondary support skill (like Shield or Fencer), the 2-Handed skill grants **1.5x the normal `accumulated_skill_bonus`** per level to balance the stat growth economy.

- **1-Handed**
  - **Split:** 70 VIT / 30 AGI
  - **Description:** Levels when wielding any 1H weapon (including Unarmed). Reduces the Stamina cost of 1H martial abilities.
- **Shield**
  - **Split:** 70 VIT / 30 STR
  - **Description:** Levels when wielding a Shield in the off-hand. Increases Block Mitigation by +1% per Shield skill level, max +20% at skill level 20, and unlocks Shield-specific abilities.
- **Fencer**
  - **Split:** 70 AGI / 30 DEX
  - **Description:** Levels when wielding a 1H weapon (or Unarmed) with an **empty** off-hand. Grants baseline Dodge and Crit bonuses, and unlocks mobility/parry abilities.
- **Dual Wield**
  - **Split:** 70 DEX / 30 AGI
  - **Description:** Levels when wielding two 1H weapons. Grants guaranteed off-hand strikes but applies a scaling damage penalty per hit.
- **2-Handed**
  - **Split:** 70 STR / 30 VIT
  - **Description:** Levels when wielding a 2H weapon. Grants a 10–15% damage bonus on top of normalized base damage, increases AoE weapon ability radius, and generates extra Threat. Grants 1.5x normal skill growth.

### Hand Share XP Reference

Weapon/support XP is awarded per qualifying action. Auto-attack budgets scale with the configured attack interval to normalize the total theoretical XP rate; hand-share distribution conserves each action's resulting budget. Dual 1H, fist-weapon/empty-hand, and bare-hand allocations use five shares. The provisional 2H baseline uses three shares: two weapon shares and one 2-Handed share, giving the weapon skill two-thirds and 2-Handed one-third of the action XP. This ratio is open to discussion and tuning; total action XP must remain conserved. The entire Hand Share XP system is a provisional baseline, open to discussion and tuning. Qualifying weapon abilities train the equipped weapons rather than their unlock skill. See [[Skills & Proficiencies]] for the allocation breakdown and open authoring details. These XP shares do not by themselves change the 1.5x permanent 2-Handed growth bonus above.

## Armor Skills
Armor skills govern survivability, mitigation layers, and avoidance. All armor skills grant scaling Anti-Crit and feed the stat growth engine based on the physical demands of the armor type.

- **Heavy Armor**
  - **Split:** 70 STR / 30 VIT
  - **Description:** Grants scaling Armor Rating (Physical Mitigation).
- **Medium Armor**
  - **Split:** 70 VIT / 30 AGI
  - **Description:** Grants scaling Maximum Health.
- **Light Armor**
  - **Split:** 70 AGI / 30 WIS
  - **Description:** Grants scaling Evasion (Bonus Dodge Chance).

## Magic Schools
Magic schools govern elemental damage, healing, buffs, debuffs, and summoning. Hybridization occurs when a player combines a magic school with a weapon or support skill.

- **Fire Magic**
  - **Split:** 70 INT / 30 WIS
  - **Description:** Pure burst damage and DoTs.
- **Frost Magic**
  - **Split:** 70 INT / 30 AGI
  - **Description:** Slows, crowd control, and damage. *(Design Note: Must include a 0-cast-time directional "Ice Slide" movement ability to facilitate kiting).*
- **Lightning Magic**
  - **Split:** 70 INT / 30 LCK
  - **Description:** Volatile damage, chain effects, and shocks. *(Design Note: Deals ~25% less base damage to balance LCK scaling; subject to prototype tuning).*
- **Light Magic**
  - **Split:** 70 WIS / 30 INT
  - **Description:** Healing, buffs, and Light damage.
- **Nature Magic**
  - **Split:** 70 WIS / 30 VIT
  - **Description:** Physical buffs, armor generation, and HoTs.
- **Shadow Magic**
  - **Split:** 70 INT / 30 WIS
  - **Description:** Debuffs, afflictions, curses, and dark damage. *(Disable / affliction / sneak-support identity.)*
- **Blood Magic**
  - **Split:** 70 VIT / 30 WIS
  - **Description:** Lifesteal, sustain, health-as-a-resource mechanics, and DoTs (Bleeds). Direct effects deal **physical** damage; **Bleed ignores Armor**. *(Design Note: Must include an ability that changes DoT damage scaling for Bleed to VIT for this skill).*
- **Dark Magic**
  - **Split:** 70 INT / 30 VIT
  - **Description:** Summoning minions, bone armor, soul manipulation, and dark damage. *(Minion / utility identity.)*

## Utility Skills
Non-combat, tactical, or field-support skills that manipulate the battlefield, information, or party state outside of direct damage/mitigation.

- **Perception**
  - **Split:** 70 DEX / 30 WIS
  - **Description:** Information gathering, enemy marking, and threat manipulation.
- **First Aid**
  - **Split:** 70 WIS / 30 DEX
  - **Description:** Out-of-combat healing, applying bandages, and curing physical ailments.
- **Beast Taming**
  - **Split:** 70 WIS / 30 AGI
  - **Description:** Taming, commanding, and synergizing with animal companions.
  - **Canonical Name:** Beast Taming. Retain the `beast_taming` tag; the alternate "Animal Handling" label from the condensed export is not adopted.
- **Stealth**
  - **Split:** 70 AGI / 30 DEX
  - **Description:** Physical concealment, sneaking, backstabs, and trap disarming. (Distinct from the magical cloaking of Shadow Magic).