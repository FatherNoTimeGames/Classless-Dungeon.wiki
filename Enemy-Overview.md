[[Home]] > [[Enemy Overview]]

# Enemy Overview

**Status: STRUCTURE LOCKED.** All generated values, multipliers, thresholds, and CC weights in the linked specifications are provisional tuning candidates under the [[Tuning & Validation]] → Tuning Protocol.

Enemies use generated derived values rather than player growth curves. Generation, behavior, threat, and fixed V1 test enemies are documented separately.

## Confirmed Decisions

- **Stat architecture:** generated flat derived values anchored to a party snapshot; no enemy growth curves. Symmetrical bands, not symmetrical formulas.
- **Snapshot:** Retain two mission snapshots; an unchanged party's next mission uses the older one (Mission N-2: mission 3 uses mission 1). Freeze this anchor for the whole mission. Include inherent stats, gear, permanent character passives, and Skill Levels; exclude temporary modifiers and player meta progression, including Encyclopedia material rewards. Average rather than sum. The existing Hub roster-swap reset/recalculation remains under safeguard review; capture timing and history initialization remain open. See [[Enemy Generation]].
- **Gear Damping Weight:** default 0.5, tunable; preserves Upgrade Feel against treadmill parity.
- **Sticky Aggro:** +10% melee / +30% ranged to switch targets; Taunt bypasses.
- **No global positional bonuses** for enemies, symmetric with players.
- **Shared caps:** enemies clamp to the same derived-stat bands as players.
- **Enrage timers:** parked, not locked.
- **V1:** hand-authored dummies; generator lands in V2.

## Related Pages

[[Enemy Generation]], [[Enemy Behavior]], [[Enemy Catalog]], [[Threat & Targeting]], [[Encyclopedia]], [[Dungeon & Mission Design]]
