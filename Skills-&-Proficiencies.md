[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]]

# Skills & Proficiencies

This page defines the proficiency system. In **Classes Dungeon**, a "Skill" represents a character's foundational training in a specific weapon type, armor type, or magic school (e.g., *Sword, 2-Handed, Heavy Armor, Fire Magic*). 

# Subpages

- [[Skill List]]

## Skill Caps and Thresholds

Skills have a maximum level cap of at least **20**. The gap between skill level thresholds required to unlock new abilities widens as the skill increases, ensuring that mastering a skill tree is a long-term campaign investment.

## Leveling Through Use & Hub Catch-Up

Skills level up strictly through active use in combat. However, to prevent players from feeling "locked in" to a single weapon type when facing specific enemy resistances, the game provides **Hub Catch-Up Mechanics**.
- **Idle Training:** Recruits left behind in the Hub can be assigned to the Training Grounds to passively gain Skill XP in a chosen weapon/armor while the active party is in the dungeon.
- **Resource Buy-In:** Players can spend a significant amount of gold/resources to instantly train a secondary skill. To preserve the value of active gameplay, this instant training is **capped at 50% of the character's highest skill level**. The final tiers of mastery must still be earned in the dungeon. Bought skill levels grant all combat benefits (Accuracy, Damage Scaling, Unlocked Abilities) but do **not** grant the permanent `accumulated_skill_bonus` described in [[Stat Math & Derived Values]]. The veteran growth advantage is earned through combat only.

## Weapon Types vs. Use Case

Weapon proficiencies are split by **Weapon Type** (e.g., Sword, Axe, Mace, Staff) and **Use Case** (e.g., 1-Handed, 2-Handed). 
- A Greatsword requires proficiency in both *Sword* and *2-Handed*. 
- This allows a character who has mastered the *2-Handed* use case via Axes to easily swing a 2H Sword later, as they already possess the grip and stance training.
- **Caster Weapons & Auto-Attack Delivery:** A weapon's type determines its auto-attack delivery and typical stat profile:
  - *Wand:* 1-Handed, ranged auto-attack, INT-scaling profile. The pure-caster sidearm.
  - *Staff:* 2-Handed, melee auto-attack, hybrid profiles authored per item/subtype (e.g., 70 WIS / 30 INT for battlemage damage; 70 WIS / 30 VIT for monk-style durability). Gives hybrid archetypes a melee weapon that still feeds magical kits.
  - All other types follow their physical form (bows/crossbows ranged; swords/axes/hammers/maces melee).

## Cross-Category Synergies

Abilities that perform general functions are designed to be as universally applicable as logically possible. 
- The **Unlock Path** determines *how* you discover the ability.
- The **Ability Logic** determines *where* it can be used.
- *Example:* If a character unlocks *Mighty Strike* (an ability that guarantees a hit and crit on the next attack) via the *2-Handed* skill, they can still use it to modify their next shot if they later equip a Bow. The ability's logic applies universally, regardless of the skill tree that unlocked it.

## Information Gathering: Scout & Hub Intel

Transparency is a core design pillar, but information must be earned rather than free. Information gathering exists on two layers:

- **Scout / Perception Skill (In-Run, Specific):** A utility skill that levels through use like any other. Abilities revealed by this skill allow a character to inspect **individual enemies** during a mission (resistances, vulnerabilities, status immunities, threat tendencies). See [[RTwP Combat Core]] for the readability rules this supports.
- **Hub Intel Upgrade (Pre-Expedition, General):** A Hub-side upgrade, documented in [[Hub & Persistence]], purchased between expeditions. It provides **general information** about the enemies expected in a mission before departure (composition and tendencies), but not per-enemy exact values.

## Unarmed / Fists

Every character inherently possesses the **Unarmed / Fists** skill. This ensures that even if a character is disarmed or chooses not to equip a weapon, they always have an active skill to train, guaranteeing continuous `accumulated_skill_bonus` growth for their physical stats.