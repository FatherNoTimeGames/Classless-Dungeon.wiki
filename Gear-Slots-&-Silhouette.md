[[Home]] > [[Gear Slots & Silhouette]]

# Gear Slots & Silhouette

> **Review note:** The armor share example disagrees with its listed weights. See the arithmetic review in [[Open Questions]]. Original values are retained pending review.

Characters equip items across **9 slots**: 5 Armor, 2 Weapon, and 2 Jewelry. The silhouette is intentionally lean to preserve the Relative Delta Rule (see [[Tuning & Validation]]) and to keep the controller-first character sheet navigable.

## Armor Slots (5)

| Slot | Coverage Weight | Notes |
|---|---|---|
| Head | Minor (1 XP share) | |
| Chest | Major (2 XP shares) | |
| Legs | Major (2 XP shares) | |
| Hands | Minor (1 XP share) | |
| Boots | Minor (1 XP share) | |

Coverage weights govern the **Armor Slot Weighting** rule for Skill XP Pool distribution (see [[Skills & Proficiencies]]). A character wearing 4 Heavy pieces and 1 Light Helm feeds Heavy Armor 8/9 of their armor XP and Light Armor 1/9, preventing single-piece off-type exploitation.

## Weapon Slots (2)

| Slot | Notes |
|---|---|
| Main Hand | Determines auto-attack delivery, damage type split, and Damage Scaling profile. |
| Off-Hand | Shield, Focus, second 1H weapon (Dual Wield), or empty (Fencer). Governs which Support Skills are active. |

The off-hand slot is never "locked." It is either occupied or explicitly empty, and both states are meaningful (Fencer requires empty; Shield requires occupied).

## Jewelry Slots (2)

| Slot | Notes |
|---|---|
| Amulet | Draws from the full affix pool. |
| Ring | Draws from the full affix pool. |

Both jewelry slots are unrestricted. Build-defining, high-impact affixes are not sequestered to a single slot. A character may wear two rings, two amulets, or one of each. **Jewelry carries no set bonus** — sets are an armor-only phenomenon (see [[Gear Slots & Silhouette]] → Set Bonuses via Base Families).

## Slot Count & the Relative Delta

At 9 slots, each piece's share of the total stat budget is thinner than at 7. The gear stat ceiling (+1 to +5 per stat) should be treated as a tuning floor, not a ceiling: if playtests show loot reading as noise, the first adjustment is raising the per-item stat bonus (+5 → +6/+7), not reducing the slot count. Recorded in the [[Derived Stats]] tuning protocol.

## Set Bonuses via Base Families

Every item is authored from a base — a thematic family such as Iron, Steel, Shadowweave, or Ruby. The base supplies the item’s shell: slot, armor rating or base damage range, scaling profile, auto-attack speed, and a set family tag. The base is the inherent shell already defined in [[Armor Data Model]]. Sets add only the family tag and its bonus.

- **Armor-only.** Sets apply to the 5 armor slots. Weapons carry no set family tag. Jewelry carries no set bonus.
- **Bonus scales with pieces worn: 2 / 3 / 4.** Bonuses are authored once per family and reused across every piece of that family. A 5th piece of the same family adds no further set bonus, so swapping one piece for a better affix block does not silently lose extra set value.
- **Small by rule.** Because every family carries a bonus, each bonus is deliberately minor. A full set bonus must be worth less than one Major block swap. Sets support an archetype; they do not gate a build.
- **Signature sets are manual and out-of-pool.** Normal sets are family bonuses. Signature sets are bespoke, hand-authored, rare, multi-item effects. Signature sets are deferred from V1 alongside signature blocks.
- **Grammar reuse.** A family set bonus is conceptually a collection-scope tag. It uses the same matching grammar as blocks, applied at the item-set level instead of the ability level.

Balance risks:

- Families reintroduce a mild collection vector. This is acceptable because families are common and their bonuses supplement rather than determine builds. Watch for chase-feel in playtest.
- Full armor sets compound set bonus plus maximum Armor Skill XP share. This is intended for the tank builds, but the small-sizing guardrail exists so hybrids are not punished for mixing armor types.
