[[Home]] > [[Classless Characters]] > [[Stat Math & Derived Values]]

# Stat Math & Derived Values

**Status: PROVISIONAL TUNING BASELINE.** Every number on this page is a starting value for prototype validation, not a locked rule. Changes require playtest evidence or explicit co-designer agreement.

## Inherent vs. Effective Stats

To protect the leveling curve from being distorted by loot, stats are split into two categories:
- **Inherent Stats:** The character's "flesh and blood" baseline. This is the sum of their `stat_base` and all accumulated `stat_growth`.
- **Effective Stats:** The character's Inherent Stats PLUS all bonuses from gear, buffs, and passives. Effective Stats are used for all combat calculations (damage, mitigation, etc.), but **only Inherent Stats** are used in the leveling growth formula.

## Growth Formula

- `stat_growth = (stat_base × 1.0 ÷ (stat_current + 5)) + accumulated_skill_bonus`
- **`stat_base`:** The innate foundation of the character in that stat, established at hire/creation. This never changes. (Min: 3, Max: 10).
- **`stat_current`:** The character's **Inherent Stat** value right now, before the level-up. (Gear bonuses are strictly excluded).
- **`stat_growth`:** The exact amount added to `stat_current` upon leveling up.
- **`accumulated_skill_bonus`:** The permanent, non-decaying sum of all historical **combat-earned** skill investments linked to this stat, split by the **skill's canonical Growth Split** (not the item's damage profile). See [[Skill List]] for each skill's split.

### Skill Permanence & The Veteran Advantage
Skill levels earned in combat are permanent. The `accumulated_skill_bonus` granted by an earned skill is permanently added to the character's growth pool, **even if they unequip the weapon or switch to a different skill** (including Unarmed/Fists).
- **Weighted Split:** The bonus is split by the skill's Growth Split. If Sword scales 70 STR / 30 DEX, earning Sword Level 10 grants a permanent +0.035 STR and +0.015 DEX per level-up.
- **Earned vs. Bought:** To prevent meta-gaming (e.g., buying throwaway skills just to boost growth rates), **Hub Catch-Up Training does NOT grant the permanent `accumulated_skill_bonus`.** Bought skill levels grant all combat benefits (Accuracy, Damage Scaling, Unlocked Abilities), but they do not alter the character's innate, long-term biological growth curve. The veteran advantage is earned through combat, not gold.
- **Deferred:** A reset or respec mechanic interacting with earned vs. bought skill levels may be explored in a future design pass.

### New Hire Minimums
- **Stat Floor:** No `stat_base` can be generated lower than **3**.
- **Stat Ceiling:** No `stat_base` can be generated higher than **10**.
- **Total Pool Minimum:** The sum of all 7 `stat_base` values must be at least **28**.

Exact reference curve (closed-form: `stat(t) = sqrt(2 × stat_base × t + (stat_base + 5)^2) - 5`):

| Level | STR(8) | DEX(6) | VIT(7) | AGI(9) | INT(3) | WIS(4) | LCK(5) |
|---|---|---|---|---|---|---|---|
| 1 | 8.0 | 6.0 | 7.0 | 9.0 | 3.0 | 4.0 | 5.0 |
| 10 | 13.1 | 10.8 | 12.0 | 14.3 | 7.2 | 8.5 | 9.9 |
| 20 | 17.1 | 14.8 | 16.2 | 18.7 | 10.2 | 11.9 | 13.7 |
| 30 | 20.5 | 18.1 | 19.7 | 22.4 | 12.8 | 14.9 | 17.0 |
| 40 | 23.4 | 21.0 | 22.8 | 25.6 | 15.1 | 17.4 | 19.9 |
| 50 | 26.1 | 23.6 | 25.6 | 28.5 | 17.2 | 19.7 | 22.6 |
*(Note: A base 10 stat reaches ~30.0 at level 50).*

## Derived Stat Conversions

- **Dodge Chance:** AGI × 1.5, plus Light Armor proficiency at 0.5% per skill level. Cap: 75% total.
- **Critical Strike Chance:** LCK × 3. Cap: 75%, reduced by the target's Anti-Crit.
- **Critical Multiplier:** 2.0×, uniform across physical attacks, spells, DoTs, and HoTs.
- **Maximum Health:** 50 + VIT × 10 + Level × 5.
- **Maximum Mana:** 50 + INT × 10.
- **Mana Regeneration:** 1 + WIS × 0.4 per second.
- **Magic Resistance:** WIS × 1.5. Cap: 40% total for the WIS blanket component. Specific elemental resistances from gear, passives, or statuses are added per element, and each element's total resistance is capped at 75%.
- **Accuracy:** Equal to the relevant Skill Level, plus flat modifiers from gear/statuses. Trades 1:1 against Dodge. Final hit chance clamped 5–95%.
- **Anti-Crit:** 0.25% per armor skill level (all armor types), plus explicit gear and passives.
- **Block Chance:** Base Block Chance from the equipped Shield, plus modifiers from abilities, gear, or passives. Cap: 30% total.
- **Block Mitigation:** Base 30%, plus Shield Support Skill at +1% per skill level (max +20% at skill level 20), plus gear/passive/ability modifiers. Permanent sources soft cap at 60%. Absolute hard cap is 75%. Temporary long-cooldown abilities may exceed the 60% soft cap up to the 75% hard cap.

## Upgrade Feel Principles

- **Relative Delta Rule:** Because Inherent Stats remain small (capping around 25-30 at endgame), gear bonuses are also kept small (starting at +1, capping around +4 or +5). A single +2 gear upgrade represents a massive ~10% increase to a character's Effective Stat, making loot feel incredibly impactful.
- **Band Discipline:** Caps sit above what typical stat-plus-gear totals reach. A character should only approach a cap with a dedicated endgame build.
- **Parallel Enemy Curve:** Enemy stats use a Lagging Snapshot (Expedition N-1), excluding temporary buffs and runtime modifiers. Swapping an active party member in the Hub immediately recalculates that snapshot for the new composition. Full inclusion, averaging, and damping rules live in [[Enemy Design & Threat]]. Exact capture timing for an unchanged roster remains open.
- **Headroom Audit:** If any derived stat sits within 10% of its cap for a typical build, revisit the conversion or the cap before adding content that pushes it further.

## Feel Targets & UI Transparency

- **Pacing:** Trash enemy time-to-kill is ~30 seconds under party focus. Boss fights run up to 3 minutes.
- **Dodge Tank Survivability:** Enemies successfully hit a dodge-focused tank only 40–60% of the time.
- **Crit Frequency:** A dedicated LCK build reaches ~60–75% crit frequency in the late game, making the sacrifice of flat damage mathematically and visually worthwhile.
- **Resource Flow (Sustain vs. Burst):** A WIS-focused support sustains its casting rotation ~90% of a fight due to high mana regeneration. An INT-focused burst caster sustains its rotation ~40% of the time.
- **Transparency UI (Derived-Stat Tooltips):** The Character Sheet shows each mitigation/avoidance stat as its **raw input** number (Total Armor Rating, Dodge %, Magic Resist %, Crit %, Block %, Block Mitigation). Inspecting that number (hover on mouse; a Details/inspect button on controller, per the Controller-First platform priority) opens a **breakdown tooltip** showing the formula output, any block-added flat %, the running total, and the cap.
  - *Dodge sub-case:* the breakdown additionally lists the expected enemy hit chance against the boss — **in the Hub**, for each available mission (side-by-side expedition planning); **during a Mission**, for the current mission's boss only.

## Tuning Protocol

- All constants on this page live in an exported, hot-reloadable `TuningConfig` resource per [[Coding Principles]]. No hardcoded values in gameplay scripts.
- Calibration scenarios: trash pack, miniboss, and boss encounters, run against level 10 / 30 / 50 snapshots of three reference builds (dodge tank, INT burst caster, WIS sustain support).
- Any change to this page requires either playtest evidence from those scenarios or explicit co-designer agreement.