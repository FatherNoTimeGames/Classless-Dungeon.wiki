[[Home]] > [[Classless Characters]] > [[Stat Math & Derived Values]]

# Stat Math & Derived Values

**Status: PROVISIONAL TUNING BASELINE.** Every number on this page is a starting value for prototype validation, not a locked rule. Changes require playtest evidence or explicit co-designer agreement.

## Inherent vs. Effective Stats

To protect the leveling curve from being distorted by loot, stats are split into two categories:
- **Inherent Stats:** The character's "flesh and blood" baseline. This is the sum of their `stat_base` and all accumulated `stat_growth`. 
- **Effective Stats:** The character's Inherent Stats PLUS all bonuses from gear, buffs, and passives. Effective Stats are used for all combat calculations (damage, mitigation, etc.), but **only Inherent Stats** are used in the leveling growth formula.

## Growth Formula

- `stat_growth = (stat_base × 1.0 ÷ (stat_current + 5)) + accumulated_skill_bonus`
- **`stat_base`:** The innate foundation of the character in that stat, established at hire/creation. This never changes.
- **`stat_current`:** The character's **Inherent Stat** value right now, before the level-up. (Gear bonuses are strictly excluded from this value).
- **`stat_growth`:** The exact amount added to `stat_current` upon leveling up.
- **`accumulated_skill_bonus`:** The permanent, non-decaying sum of all historical skill investments linked to this stat. 

### Skill Permanence & The Veteran Advantage
Skill levels are permanent. The `accumulated_skill_bonus` granted by a skill is permanently added to the character's growth pool, **even if they unequip the weapon or switch to a different skill**. 
- *Example:* If a character levels Sword to 10, they gain a permanent +0.05 `accumulated_skill_bonus` to STR/DEX. If they later switch to a Staff (INT/WIS), they continue to receive that +0.05 STR/DEX bonus every time they level up. This mathematically rewards long-term investment in veteran recruits.

### New Hire Minimums
To prevent "dead" recruits during generation, character creation enforces two safety nets:
- **Stat Floor:** No `stat_base` can be generated lower than **3**. This ensures a minimum viable growth curve for every attribute.
- **Total Pool Minimum:** The sum of all 7 `stat_base` values must meet a minimum threshold (e.g., 28 total points), preventing characters from rolling entirely minimum stats.

Reference curve (sample recruit, growth only, no active skill bonuses, multiplier 1.0):

| Level | STR(8) | DEX(6) | VIT(7) | AGI(9) | INT(3) | WIS(4) | LCK(5) |
|---|---|---|---|---|---|---|---|
| 1 | 8.0 | 6.0 | 7.0 | 9.0 | 3.0 | 4.0 | 5.0 |
| 10 | 12.7 | 10.0 | 11.5 | 14.3 | 5.5 | 7.0 | 8.7 |
| 20 | 16.5 | 13.4 | 15.2 | 18.6 | 7.6 | 9.6 | 11.9 |
| 30 | 19.7 | 16.2 | 18.3 | 22.1 | 9.4 | 11.8 | 14.5 |
| 40 | 22.5 | 18.6 | 20.9 | 25.2 | 10.9 | 13.6 | 16.7 |
| 50 | 25.0 | 20.7 | 23.2 | 27.8 | 12.2 | 15.2 | 18.6 |

## Derived Stat Conversions

- **Dodge Chance:** AGI × 2, plus Light Armor proficiency at 0.5% per skill level. Cap: 60% total.
- **Critical Strike Chance:** LCK × 4. Cap: 75%, reduced by the target's Anti-Crit.
- **Critical Multiplier:** 2.0×, uniform across physical attacks, spells, DoTs, and HoTs.
- **Maximum Health:** 50 + VIT × 10 + Level × 5.
- **Maximum Mana:** 50 + INT × 10.
- **Mana Regeneration:** 1 + WIS × 0.4 per second. Stamina regeneration baseline (fast, after a short delay) to be set in prototype.
- **Magic Resistance:** WIS × 1.5. Cap: 40% total.
- **Accuracy:** Equal to the relevant Skill Level, plus flat modifiers from gear/statuses. Trades 1:1 against Dodge. Final hit chance clamped 5–95%.
- **Anti-Crit:** 0.25% per armor skill level (all armor types), plus explicit gear and passives.

## Upgrade Feel Principles

- **Relative Delta Rule:** Because Inherent Stats remain small (capping around 25-30 at endgame), gear bonuses are also kept small (starting at +1, capping around +4 or +5). A single +2 gear upgrade represents a massive ~10% increase to a character's Effective Stat, making loot feel incredibly impactful.
- **Band Discipline:** Caps sit above what typical stat-plus-gear totals reach. A character should only approach a cap with a dedicated endgame build.
- **Parallel Enemy Curve:** Enemy accuracy and damage scale on the same level curve (defined in [[Enemy Design & Threat]]), so upgrades read as pulling ahead in chosen lanes rather than treadmill parity.
- **Headroom Audit:** If any derived stat sits within 10% of its cap for a typical build, revisit the conversion or the cap before adding content that pushes it further.

## Feel Targets (Prototype Calibration Hypotheses)

- **Pacing:** Trash enemy time-to-kill is ~30 seconds under party focus. Boss fights run up to 3 minutes.
- **Dodge Tank Survivability:** Enemies successfully hit a dodge-focused tank only 40–60% of the time.
- **Crit Frequency:** A dedicated LCK build reaches ~60–75% crit frequency in the late game, making the sacrifice of flat damage mathematically and visually worthwhile.
- **Resource Flow (Sustain vs. Burst):** A WIS-focused support sustains its casting rotation ~90% of a fight due to high mana regeneration. An INT-focused burst caster sustains its rotation ~40% of the time, relying on a massive mana pool to dump high-impact spells before waiting for slow regeneration or using potions.

## Tuning Protocol

- All constants on this page live in an exported, hot-reloadable `TuningConfig` resource per [[Coding Principles]]. No hardcoded values in gameplay scripts.
- Calibration scenarios: trash pack, miniboss, and boss encounters, run against level 10 / 30 / 50 snapshots of three reference builds (dodge tank, INT burst caster, WIS sustain support).
- Any change to this page requires either playtest evidence from those scenarios or explicit co-designer agreement.