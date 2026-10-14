[[Home]] > [[Classless Characters]] > [[Skills & Proficiencies]]

# Skills & Proficiencies

This page defines the proficiency system. In **Classless Dungeon**, a "Skill" represents a character's foundational training in a specific weapon type, support stance, armor type, magic school, or utility discipline (full catalog: [[Skill List]]). Skills level through use, grant combat benefits, and feed permanent stat growth via `accumulated_skill_bonus` (see [[Stat Math & Derived Values]]).

## Skill Caps and Thresholds

Skills have a maximum level cap of at least **20**. The gap between skill level thresholds required to unlock new abilities widens as the skill increases, ensuring that mastering a skill tree is a long-term campaign investment.

## Leveling Through Use & Hub Catch-Up

Skills level up through active use in combat, governed by **Skill XP Per Action** below. To prevent players from feeling "locked in" to a single weapon type when facing specific enemy resistances, the game provides **Hub Catch-Up Mechanics**.
- **Idle Training:** Recruits left behind in the Hub can be assigned to the Training Grounds to passively gain Skill XP in a chosen weapon/armor while the active party is in the dungeon.
- **Resource Buy-In:** Players can spend a significant amount of gold/resources to instantly train a secondary skill. To preserve the value of active gameplay, this instant training is **capped at 50% of the character's highest skill level**. The final tiers of mastery must still be earned in the dungeon. Bought skill levels grant all combat benefits (Accuracy, Damage Scaling, Unlocked Abilities) but do **not** grant the permanent `accumulated_skill_bonus` described in [[Stat Math & Derived Values]]. The veteran growth advantage is earned through combat only.

## Skill XP Per Action

Skill XP is awarded **per qualifying action**, rather than generated as an end-of-encounter reward. A qualifying weapon action, including an auto-attack, produces an XP budget `X` that is distributed across the character's weapon/support skills according to their equipped hands.

**Conservation rule:** For an action awarding `X` XP, all hand-skill allocations must total exactly `X`, regardless of the weapon configuration. Repeated shares feed the same skill; they do not create extra XP budgets.

The amount `X` and exactly which actions qualify remain tuning/authoring decisions. Qualifying weapon abilities train the equipped weapons, regardless of the skill through which the ability was discovered. Separate unlock metadata, equipment legality, and XP routing when authoring abilities.

### Hand Share XP

**Status: PROVISIONAL BASELINE — open to discussion and tuning.** This applies to the entire hand-share system, including recipient selection, multiplicities, and allocation weights. The examples below are the current working baseline, not locked design. Any revised allocation must conserve the action's total XP budget.

| Equipment configuration | XP recipients and multiplicities | Allocation |
| --- | --- | --- |
| 1H Axe + 1H Sword | Axe ×1, Sword ×1, Dual Wield ×1, 1-Handed ×2 | Five shares: each share receives `X / 5`; 1-Handed receives `2X / 5` in total. |
| 2H Sword | Sword ×2, 2-Handed ×1 | Provisional three-share baseline: Sword receives `2X / 3`; 2-Handed receives `X / 3`. |
| Fist weapon + empty off-hand | Unarmed/Fists ×2, 1-Handed ×2, Fencer ×1 | Five shares: Unarmed/Fists `2X / 5`, 1-Handed `2X / 5`, Fencer `X / 5`. |
| Both hands empty | Unarmed/Fists ×2, 1-Handed ×2, Dual Wield ×1 | Five shares: Unarmed/Fists `2X / 5`, 1-Handed `2X / 5`, Dual Wield `X / 5`. |

For example, an Axe/Sword action awarding 30 XP gives Axe 6, Sword 6, Dual Wield 6, and 1-Handed 12. The total is 30 XP. A fist-weapon/empty-hand action gives Unarmed/Fists 12, 1-Handed 12, and Fencer 6; bare hands give the same first two allocations and Dual Wield 6.

**Provisional 2H allocation — open to discussion and tuning:** The current baseline honors both weapon-hand shares and divides by **three**, so a 30-XP action gives Sword **20 XP** and 2-Handed **10 XP**. The relative weapon/support weighting may change after discussion or playtesting. Any revised allocation must still preserve the 30-XP total. This corrects the earlier `XP / 2` shorthand without locking the 2:1 ratio.

For any specified configuration, calculate:

```text
xp_per_share = action_xp / total_share_weight
xp_for_skill = xp_per_share × that_skill_share_weight
```

The divisor is the total share weight, not the number of distinct skills. For dual-wielded weapons of the same type, both weapon shares accumulate into that one weapon skill; the total remains unchanged.

### Cross-Compatible Ability XP

The skill that reveals an ability and the equipment on which the ability works are separate concerns. A character may use an ability discovered through Axe while wielding a Sword if its authored legality permits it.

**Confirmed routing:** Qualifying weapon abilities train the equipped weapon skills rather than the ability's unlock skill. An Axe-origin ability used with a Sword trains the Sword configuration; it does not train Axe merely because Axe revealed the ability. The current hand-share baseline distributes that weapon-action XP across the equipped weapon/support recipients above.

Unlock skill, equipment requirements, and XP category/routing are separate authored concerns. Do not interpret a single Axe tag as all three. Spell and utility XP rules need their own routing; holding a Sword does not turn every spell into a weapon-training action. See [[Abilities & Spells]].

The existing Strong Strike entry explicitly grants XP only to the equipped weapon's weapon skill. Decide whether it retains that exception or joins the unified hand-share allocation when finalizing the ability-tagging rules. See [[Abilities & Spells]] and [[Ability List]].

### Progression and Feedback

- **Capped skills:** The existing rule that capped skills drop out and redistribute their share is retained in principle. Its exact interaction with weighted shares and all-capped configurations needs definition under the per-action model.
- **Permanent growth:** Hand-share XP is separate from permanent `accumulated_skill_bonus`. The existing 1.5x 2-Handed growth bonus is not automatically removed or doubled. Review the combined balance explicitly. See [[Skill List]] and [[Stat Math & Derived Values]].
- **No manual XP exclusion toggle:** The existing design avoids manual funneling controls. Eligibility and equipment determine the recipients; capped-skill exceptions are explicit.
- **Transparency:** Each awarded action should be inspectable by total XP and recipient allocation. An encounter summary can aggregate those awards; it does not create a second XP budget.
- **Retired encounter gate:** The old encounter-wide 15% output / three-use contribution threshold and end-of-encounter forfeiture rules are superseded by the per-action model. Any future anti-farming or meaningful-action restrictions need explicit authoring rather than silently restoring that encounter gate.

### Remaining Allocation Work

- Define the concrete authoring schema that separates unlock skill, equipment legality, and XP routing, including interactions with existing affix scope tags.
- Specify Shield/Focus and other hand configurations not covered by the confirmed examples.
- Define XP events and allocation for Armor, Magic, and Utility skills, including whether they share or have separate action budgets.
- Define one XP-bearing action for dual strikes, multi-hit attacks, periodic ticks, misses, and triggered counter-attacks to prevent accidental duplicate awards.
- Define rounding/remainders and maximum-level redistribution while preserving the intended action budget.
- Compare XP per unit of combat time as well as XP per action; equal awards per action do not by themselves normalize different attack speeds.

### Weapon Speed and XP Rate — Open Tuning Decision

Equal XP per action does not imply equal XP per unit of combat time. At a fixed 30 XP per auto-attack, a 0.8-second Dagger earns 37.5 XP/second while a 2.4-second Greatsword earns 12.5 XP/second under uninterrupted attacks. This compares total weapon/support budgets, before share allocation, and does not predict actual encounter progression.

No speed-normalization rule has been adopted. Keep the fixed per-action budget as the current baseline while comparing meaningful XP/minute in representative encounters. An alternative to discuss is an interval-scaled auto-attack budget (`action_xp = target_xp_rate × authored_attack_interval`); it changes XP per attack while preserving the distribution total for each attack. Activated abilities require a separate policy rather than automatically inheriting the equipped weapon's swing interval.

Whether normalization uses authored or effective speed, how dual strikes form one XP-bearing action, and whether haste should accelerate learning remain open. See [[Weapon Data Model]] and [[Stat Math & Derived Values]].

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