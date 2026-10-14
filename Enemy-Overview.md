[[Home]] > [[Enemy Overview]]

# Enemy Overview

**Status: STRUCTURE LOCKED.** All generated values, multipliers, thresholds, and CC weights in the linked specifications are provisional tuning candidates under the [[Tuning & Validation]] → Tuning Protocol.

Enemies use generated derived values rather than player growth curves. Generation, behavior, threat, and fixed V1 test enemies are documented separately.

## Confirmed Decisions

- **Stat architecture:** generated flat derived values anchored to a party snapshot; no enemy growth curves. Symmetrical bands, not symmetrical formulas.
- **Snapshot:** Lagging Snapshot (Expedition N-1) for an unchanged party composition; recalculate immediately when an active party member is swapped in the Hub. Include inherent stats, gear, passives, and Skill Levels; exclude temporary buffs and runtime modifiers. Average rather than sum. Exact capture timing for an unchanged roster remains open.
- **Gear Damping Weight:** default 0.5, tunable; preserves Upgrade Feel against treadmill parity.
- **Sticky Aggro:** +10% melee / +30% ranged to switch targets; Taunt bypasses.
- **No global positional bonuses** for enemies, symmetric with players.
- **Shared caps:** enemies clamp to the same derived-stat bands as players.
- **Enrage timers:** parked, not locked.
- **V1:** hand-authored dummies; generator lands in V2.

## Related Pages

[[Enemy Generation]], [[Enemy Behavior]], [[Enemy Catalog]], [[Threat & Targeting]], [[Encyclopedia]], [[Dungeon & Mission Design]]
