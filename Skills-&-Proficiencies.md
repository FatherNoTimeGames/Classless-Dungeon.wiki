[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]]

# Skills & Proficiencies

This page defines the proficiency system. In **Classless Dungeon**, a "Skill" represents a character's foundational training in a specific weapon type, support stance, armor type, magic school, or utility discipline (full catalog: [[Skill List]]). Skills level through use, grant combat benefits, and feed permanent stat growth via `accumulated_skill_bonus` (see [[Stat Math & Derived Values]]).

## Skill Caps and Thresholds

Skills have a maximum level cap of at least **20**. The gap between skill level thresholds required to unlock new abilities widens as the skill increases, ensuring that mastering a skill tree is a long-term campaign investment.

## Leveling Through Use & Hub Catch-Up

Skills level up through active use in combat, governed by the **Skill XP Pool** below. To prevent players from feeling "locked in" to a single weapon type when facing specific enemy resistances, the game provides **Hub Catch-Up Mechanics**.
- **Idle Training:** Recruits left behind in the Hub can be assigned to the Training Grounds to passively gain Skill XP in a chosen weapon/armor while the active party is in the dungeon.
- **Resource Buy-In:** Players can spend a significant amount of gold/resources to instantly train a secondary skill. To preserve the value of active gameplay, this instant training is **capped at 50% of the character's highest skill level**. The final tiers of mastery must still be earned in the dungeon. Bought skill levels grant all combat benefits (Accuracy, Damage Scaling, Unlocked Abilities) but do **not** grant the permanent `accumulated_skill_bonus` described in [[Stat Math & Derived Values]]. The veteran growth advantage is earned through combat only.

## Skill XP Pool

**Status: PROVISIONAL.** Pool size and the contribution thresholds are calibration candidates under the tuning protocol in [[Stat Math & Derived Values]].

After each combat encounter, the game generates a fixed Skill XP pool based on the enemies defeated. The pool is divided among the character's skills as follows:

- **Passive Presence Skills:** Armor and Support skills count as active whenever their gear or stance is equipped. They claim equal shares of the pool automatically, without needing to be "used".
- **Active Contribution Skills:** Weapon and Magic School skills claim a share only if they cross the **Meaningful Contribution Threshold** during the encounter: the skill accounted for at least **15% of the character's total output** (damage, healing, or threat generated) **or** was used at least **3 times**.
- **Forfeit & Redistribution:** Active skills that fail the threshold forfeit their share; forfeited shares are redistributed equally among qualifying skills. Casting one token spell and then fighting with a weapon for the rest of the encounter yields no magic XP.
- **Max-Level Dropout:** Skills at cap stop drawing from the pool. Their share redistributes to the remaining active skills, so keeping mastered skills equipped accelerates newer skills.
- **No Manual Toggle:** Skills cannot be manually toggled off the pool. Exclusion is organic: stop using an active skill in combat (it forfeits its share), or unequip passive-presence gear (e.g., wear lighter armor to stop feeding Heavy Armor). This prevents funneling meta-game UI while keeping the tradeoff diegetic.
- **Transparency UI:** The post-combat summary shows each qualifying skill and its share of the pool. Forfeited skills are simply omitted from the breakdown (no "0% - Unused" lines).

### Hand Share XP

The revised source introduces hand-based weapon/support XP shares:

| Equipment configuration | Weapon/support share breakdown | Total shares |
| --- | --- | ---: |
| Two 1H weapons | Main-hand weapon: 1; 1-Handed: 1 for the main hand; off-hand weapon: 1; 1-Handed: 1 for the off hand; Dual Wield: 1 | 5 |
| One 2H weapon | Weapon: 2, representing both hands; 2-Handed: 1 | 3 |

These are **share counts, not distinct skill counts**. Both 1-Handed entries feed the same skill. A 2H weapon's two weapon shares feed one weapon skill. If both 1H weapons have the same type, their weapon shares likewise feed the same skill. The intended tradeoff is that fewer shares let a 2H configuration concentrate its weapon/support XP allocation.

**Integration remains provisional.** The existing system awards an encounter pool, while the new source describes an advantage "per action." Whether hand shares weight that encounter pool or replace it with action-based awards must be decided. Allocation for Shield, Fencer, empty hands, armor, magic, and utility skills is not supplied by this hand-share example. Contribution thresholds, capped-skill redistribution, and the existing encounter-pool baseline remain documented above until that integration is settled.

XP shares are separate from permanent `accumulated_skill_bonus`. The existing 2-Handed growth multiplier is not automatically removed or doubled by this proposal; review their combined balance explicitly. See [[Skill List]] and [[Stat Math & Derived Values]].

## Skill-Driven Stat Growth

Stat growth is directly influenced by a character's active skill investments. Equipping and using specific skills feeds the `accumulated_skill_bonus`, which grants permanent, targeted stat growth bonuses per level (see [[Stat Math & Derived Values]] for the exact formulas).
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
- The **Unlock Path** determines *how* you discover the ability.
- The **Ability Logic** determines *where* it can be used.
- *Example:* If a character unlocks *Parry Mastery* via the *Sword* skill, its counter-attack benefit still applies when parrying with a Club. The ability's logic applies universally, regardless of the skill tree that unlocked it.

## Information Gathering: Perception & Hub Intel

Transparency is a core design pillar, but information must be earned rather than free. Information gathering exists on two layers:

- **Perception Skill (In-Run, Specific):** A utility skill that levels through use like any other. Abilities revealed by this skill allow a character to inspect **individual enemies** during a mission (resistances, vulnerabilities, status immunities, threat tendencies). See [[RTwP Combat Core]] for the readability rules this supports.
- **Hub Intel Upgrade (Pre-Expedition, General):** A Hub-side upgrade, documented in [[Hub & Persistence]], purchased between expeditions. It provides **general information** about the enemies expected in a mission before departure (composition and tendencies), but not per-enemy exact values.

## Unarmed / Fists

Every character inherently possesses the **Unarmed / Fists** skill. This ensures that even if a character is disarmed or chooses not to equip a weapon, they always have an active skill to train, guaranteeing continuous `accumulated_skill_bonus` growth for their physical stats.