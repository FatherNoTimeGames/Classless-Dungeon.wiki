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

Skill XP is awarded **per qualifying action**, rather than generated as an end-of-encounter reward. A qualifying weapon action produces an XP budget `X` that is distributed across the character's weapon/support skills according to their equipped hands. Auto-attack budgets are normalized by attack interval as described below; cooldown-weighted activated-ability budgets are a separate proposal.

**Conservation rule:** For an action awarding `X` XP, all hand-skill allocations must total exactly `X`. Repeated shares feed the same skill; they do not create extra XP budgets. Speed normalization changes the auto-attack budget per attack so faster and slower weapons can have comparable total XP rates. Hand Share XP then distributes that budget without multiplying it.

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

Unlock skill, equipment requirements, and XP category/routing are separate authored concerns. An item boosting Axe abilities still boosts an Axe ability performed with a Sword; its authored Axe affix identity remains, while the action trains the equipped weapons. Do not interpret a single Axe tag as all these roles. Spell and utility XP rules need their own routing; holding a Sword does not turn every spell into a weapon-training action. See [[Abilities & Spells]].

The existing Strong Strike entry explicitly grants XP only to the equipped weapon's weapon skill. Decide whether it retains that exception or joins the unified hand-share allocation when finalizing the ability-tagging rules. See [[Abilities & Spells]] and [[Ability List]].

### Progression and Feedback

- **Capped skills:** The existing rule that capped skills drop out and redistribute their share is retained in principle. Its exact interaction with weighted shares and all-capped configurations needs definition under the per-action model.
- **Permanent growth:** Hand-share XP is separate from permanent `accumulated_skill_bonus`. The existing 1.5x 2-Handed growth bonus is not automatically removed or doubled. Review the combined balance explicitly. See [[Skill List]] and [[Stat Math & Derived Values]].
- **No manual XP exclusion toggle:** The existing design avoids manual funneling controls. Eligibility and equipment determine the recipients; capped-skill exceptions are explicit.
- **Transparency:** Each awarded action should be inspectable by total XP and recipient allocation. An encounter summary can aggregate those awards; it does not create a second XP budget.
- **Retired encounter gate:** The old encounter-wide 15% output / three-use contribution threshold and end-of-encounter forfeiture rules are superseded by the per-action model. Any future anti-farming or meaningful-action restrictions need explicit authoring rather than silently restoring that encounter gate.

### Remaining Allocation Work

- Implement the agreed role-separated tag/Inspector authoring approach; exact schema names, requirements syntax, and validation remain to be specified.
- Specify Shield/Focus and other hand configurations not covered by the confirmed examples.
- Define XP events and allocation for Armor, Magic, and Utility skills, including whether they share or have separate action budgets.
- Define one XP-bearing action for dual strikes, multi-hit attacks, periodic ticks, and triggered counter-attacks to prevent accidental duplicate awards. Completed attacks that miss through hit/evasion resolution still qualify for XP.
- Define rounding/remainders and maximum-level redistribution while preserving the intended action budget.
- Compare XP per unit of combat time as well as XP per action; equal awards per action do not by themselves normalize different attack speeds.

### Weapon Speed and Auto-Attack XP — Provisional Baseline

**Agreed direction:** Account for weapon speed in the auto-attack award formula rather than compensate with a different XP-cost curve for each weapon skill. Normalize the total auto-attack training budget before distributing it through Hand Share XP.

```text
auto_attack_xp = target_auto_attack_xp_per_second × effective_attack_interval_seconds
skill_xp = auto_attack_xp × skill_share_weight / total_share_weight
```

The target rate is an exported tuning value. As an illustrative example, a target of 10 XP/second gives a 0.8-second Dagger 8 XP per qualifying attack and a 2.4-second Greatsword 24 XP per qualifying attack. Under uninterrupted qualifying attacks, both generate 10 total XP/second before distribution. This is a formula baseline, not a locked numerical XP rate.

This replaces the earlier goal of identical auto-attack XP per action with comparable total auto-attack XP per combat time. Hand-share weights still intentionally affect how much each individual skill receives; equal total rates do not guarantee equal per-skill progression. Actual encounter rates can differ through movement, interruptions, and action eligibility.

**Confirmed interval choice:** Use the effective simulation interval after speed modifiers, not the authored base value and not how long the player happened to wait before attacking. A Sword changed from 1.4 seconds to 1.0 second by a speed buff uses 1.0 second in the XP formula. This keeps the theoretical total auto-attack XP rate neutral to haste. Waiting or pausing alone does not generate training credit. Snapshot the interval associated with the qualifying attack rather than retroactively changing a completed attack's award when a modifier changes.

Dual-wield attack cycles and off-hand strikes still need one explicit XP-event boundary. The normalization must not accidentally award two complete shared budgets for one combined action. See [[Weapon Data Model]].

### Qualifying Action XP — Confirmed Eligibility

Award XP for a successfully executed qualifying cast/action. Distinguish execution failure from the attack's hit result:

| Outcome | XP eligibility |
| --- | --- |
| Action fails to execute, such as invalid target, insufficient resources, or an execution-blocking range/legality failure | No XP. |
| Cast/action is cancelled or interrupted before successful completion | No XP. |
| Ineffective repetition, such as healing that restores no health or a utility action that achieves no useful effect | No XP. |
| Qualifying attack executes and hits | XP. |
| Qualifying auto-attack or ability executes but misses through evasion/hit-chance resolution | XP. |

An executed miss is practice and is not a failed cast for XP purposes. Do not require positive damage to grant attack XP, and do not interpret a `Missed` or `Dodged` result as an execution failure. Determine eligibility from the action lifecycle and effect category, not simply from the damage number. Exact useful-effect tests for buffs and utility remain authoring work, consistent with the rule that ineffective repetition earns nothing.

### Activated Ability XP — Agreed Provisional Structure

Use a common GCD-only award, a bounded cooldown bonus, and explicitly tuned exceptions for rare unusual abilities. This structure is agreed as a provisional baseline; numerical awards, bonus shape, and the cap remain tuning work.

```text
ability_xp = gcd_only_xp × bounded_cooldown_bonus
```

The bonus is 1 for an ordinary GCD-only ability. Abilities with their own cooldown may receive a larger award, but the bonus is bounded rather than increasing without limit for every second of cooldown. Rare exceptions use explicit authored values instead of hidden special cases or separate weapon-skill XP-cost curves.

**GCD participation:** Most, ideally all, activated combat abilities respect the GCD, including those with personal cooldowns. Explicit off-GCD exceptions should be few and far between. Auto-attacks retain their independent timer. Review existing interrupt, counter-attack, and movement exceptions explicitly rather than silently removing them.

**Timer semantics still to resolve:** Respecting the GCD does not itself make personal cooldowns shared or additive. In the usual overlapping model, an ability with a 2-second personal cooldown and 1-second GCD is reusable after 2 seconds, and another ability can be used after 1 second. A custom sequential model could start the 2-second personal timer after the GCD and make that ability reusable after 3 seconds; other abilities could still be used after the 1-second GCD. Do not assume that a sequential per-ability timer blocks all other abilities for its full duration. See [[RTwP Combat Core]].

**Mission pacing direction:** Prefer short cooldowns suitable for mission-based play, generally no longer than roughly 1 minute. This is a tuning guideline, not an established hard cap. Existing multi-minute estimates, including forced stealth's 3–5 minutes, need review against this direction; no replacement duration has been chosen.

**Rotation consideration:** A character can rotate several personally cooled abilities while respecting the common GCD. A bounded bonus limits the extra training reward from that rotation; it does not mathematically equalize every rotation's total XP rate. Whether that additional reward is desirable is a balance question, not evidence that each skill needs a different XP curve.

Bonus shape/cap, base-versus-effective personal cooldown selection, cast/channel duration, charges/resets, one-award-per-activation boundaries, and interaction with auto-attack XP remain open. Waiting longer than an ability's configured recovery does not increase its award. The confirmed action eligibility rules above apply regardless of the final formula.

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