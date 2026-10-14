[[Home]] > [[Skills & Proficiencies]]

# Skills & Proficiencies

This page defines character proficiencies and distinguishes them from player-owned skills. A character skill represents foundational training in a weapon type, support stance, armor type, magic school, or utility discipline (full catalog: [[Skill List]]). Character skills level through use, grant combat benefits, and feed permanent stat growth via `accumulated_skill_bonus` (see [[Derived Stats]]).

## Skill Ownership

- **Character skills:** Progression belongs to an individual recruit. The proficiency, cap, growth-split, and catch-up rules below apply to these skills.
- **Player-owned skills:** Progression belongs to the player independently of the party roster. Their abilities are meta progression passives, and they do not interact with character training, including Training Grounds, idle training, or paid catch-up. [[Salvaging]] is the first example: it is available in the Hub and between fights, has no direct battle use or consequence, and grants no character stat-growth bonus. XP, caps, and unlock rules are defined separately.

Player-owned skills support shared player-facing systems, such as the inventory, with operations useful during dungeon expeditions and outputs that feed other systems. They do not represent the player personally performing character actions such as applying bandages. Salvaging's inventory-cleanup purpose is the reason for its ownership.

First Aid remains character-owned. Its detailed mechanics are not yet designed; it is not inherently restricted to out-of-combat use and should be meaningfully distinct from other healing. Crafting remains Hub NPC progression, and Hub Intel remains a Hub-side system. Neither currently needs an in-dungeon player-skill operation. Additional player skills should have a distinct functional purpose; expanding the category alone is not a reason to move existing skills.

## Skill Caps and Thresholds

Skills have a maximum level cap of at least **20**. The gap between skill level thresholds required to unlock new abilities widens as the skill increases, ensuring that mastering a skill tree is a long-term campaign investment.

## Leveling Through Use & Hub Catch-Up

Skills level up through active use in combat, governed by [[Skill XP]]. To prevent players from feeling "locked in" to a single weapon type when facing specific enemy resistances, the game provides **Hub Catch-Up Mechanics**.
- **Idle Training:** Recruits left behind in the Hub can be assigned to the Training Grounds to passively gain Skill XP in a chosen weapon/armor while the active party is in the dungeon.
- **Resource Buy-In:** Players can spend a significant amount of gold/resources to instantly train a secondary skill. To preserve the value of active gameplay, this instant training is **capped at 50% of the character's highest skill level**. The final tiers of mastery must still be earned in the dungeon. Bought skill levels grant all combat benefits (Accuracy, Damage Scaling, Unlocked Abilities) but do **not** grant the permanent `accumulated_skill_bonus` described in [[Derived Stats]]. The veteran growth advantage is earned through combat only.

## Skill-Driven Stat Growth

Stat growth is directly influenced by a character's active skill investments. Equipping and using specific skills feeds the `accumulated_skill_bonus`, which grants permanent, targeted stat growth bonuses per level (see [[Derived Stats]] for the exact formulas).
- *Example:* Using the *Sword* skill (which scales 70 STR / 30 DEX) permanently increases the character's inherent STR and DEX growth every time they level up, even if they later swap to a different weapon.

## Weapon Types vs. Use Case

Weapon proficiencies are split by **Weapon Type** (e.g., Sword, Axe, Club, Staff) and **Support Skill** (e.g., 1-Handed, 2-Handed, Dual Wield, Shield, Fencer).
- A Greatsword requires proficiency in both *Sword* and *2-Handed*.
- This allows a character who has mastered the *2-Handed* use case via Axes to easily swing a 2H Sword later, as they already possess the grip and stance training.
- **Caster Weapons & Auto-Attack Delivery:** A weapon's type determines its auto-attack delivery and typical stat profile:
  - *Wand:* 1-Handed, ranged auto-attack, INT-scaling profile. The pure-caster sidearm.
  - *Staff:* 2-Handed, melee auto-attack, hybrid profiles authored per item/subtype (e.g., 70 WIS / 30 INT for battlemage damage; 70 WIS / 30 VIT for monk-style durability). Gives hybrid archetypes a melee weapon that still feeds magical kits.
  - All other types follow their physical form (bows/crossbows ranged; swords/axes/hammers/clubs melee).

## Cross-Category Synergies

Abilities that perform general functions are designed to be as universally applicable as logically possible.
- The **Unlock Path** determines ability discovery.
- The **Ability Logic** determines *where* it can be used.
- *Example:* If a character unlocks *Parry Mastery* via the *Sword* skill, its counter-attack benefit still applies when parrying with a Club. The ability's logic applies universally, regardless of the skill tree that unlocked it.

## Information Gathering: Perception & Hub Intel

Transparency is a core design pillar, but information must be earned rather than free. Information gathering exists on two layers:

- **Perception Skill (In-Run, Specific):** A utility skill that levels through use like any other. Abilities revealed by this skill allow a character to inspect **individual enemies** during a mission (resistances, vulnerabilities, status immunities, threat tendencies). See [[Combat Overview]] for the readability rules this supports.
- **Hub Intel Upgrade (Pre-Expedition, General):** A Hub-side upgrade, documented in [[Hub & Persistence]], purchased between expeditions. It provides **general information** about the enemies expected in a mission before departure (composition and tendencies), but not per-enemy exact values.

## Unarmed / Fists

Every character inherently possesses the **Unarmed / Fists** skill. This ensures that even if a character is disarmed or chooses not to equip a weapon, they always have an active skill to train, guaranteeing continuous `accumulated_skill_bonus` growth for their physical stats.

## Related Pages

[[Skill XP]], [[Skill List]], [[Core Stats & Progression]]
