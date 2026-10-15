[[Home]] > [[Tuning & Validation]]

# Tuning & Validation

This page owns reference builds, pacing targets, upgrade feel, headroom audits, and the tuning-change protocol. Numerical targets remain provisional unless explicitly agreed.

## Upgrade Feel Principles

- **Relative Delta Rule:** Tune gear bonuses relative to the character stats expected at each progression bracket. Around a reference stat value of 20, a +2 upgrade is a 10% increase. The older 25–30 reference band and +1 to +4/+5 gear examples are provisional examples, not permanent caps; [[Core Stats & Progression]] explicitly has no hard stat cap. Later variants and any larger bonuses require tuning, not a silent ceiling change.
- **Band Discipline:** Caps sit above what typical stat-plus-gear totals reach. A character should only approach a cap with a dedicated endgame build.
- **Enemy Progression and Difficulty:** Generate enemy presets through the shared stat framework using average active-party character level at mission launch as the initial reference. Calibrate Normal first; Easy/Hard adjust challenge and rewards. Preserve the chosen baseline throughout the mission. Gear, passive effects, temporary modifiers, and player meta rewards do not enter the initial level-based reference. Test permanent-growth divergence and mixed-level parties before adding rating inputs. See [[Enemy Generation]].
- **Headroom Audit:** If any derived stat sits within 10% of its cap for a typical build, revisit the conversion or the cap before adding content that pushes it further.

## Feel Targets

- **Pacing:** Trash enemy time-to-kill is ~30 seconds under party focus. Boss fights run up to 3 minutes.
- **Dodge Tank Survivability:** Enemies successfully hit a dodge-focused tank only 40–60% of the time.
- **Crit Frequency:** A dedicated LCK build reaches ~60–75% crit frequency in the late game, making the sacrifice of flat damage mathematically and visually worthwhile.
- **Resource Flow (Sustain vs. Burst):** A WIS-focused support sustains its casting rotation ~90% of a fight due to high mana regeneration. An INT-focused burst caster sustains its rotation ~40% of the time.

## Tuning Protocol

- All constants on this page live in an exported, hot-reloadable `TuningConfig` resource per [[Coding Principles]]. No hardcoded values in gameplay scripts.
- Calibration scenarios: trash pack, miniboss, and boss encounters, run against level 10 / 30 / 50 reference parties/builds (dodge tank, INT burst caster, WIS sustain support). Establish Normal with expected equipment/skill development, then compare Easy/Hard challenge and rewards. Test differing permanent growth, equipment strengths, party level spreads, and newly recruited members.
- Any change to this page requires either playtest evidence from those scenarios or explicit co-designer agreement.
