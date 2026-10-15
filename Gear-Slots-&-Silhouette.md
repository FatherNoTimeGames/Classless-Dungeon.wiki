[[Home]] > [[Gear Slots & Silhouette]]

# Gear Slots & Silhouette

> **Review note:** Equal versus weighted armor shares, XP triggers, and proficiency-benefit scaling are under discussion. The table preserves the older candidate weights; arithmetic examples do not lock them in. See [[Open Questions]].

Characters equip items across **9 slots**: 5 Armor, 2 Weapon, and 2 Jewelry. The silhouette is intentionally lean to preserve the Relative Delta Rule (see [[Tuning & Validation]]) and to keep the controller-first character sheet navigable.

## Armor Slots (5)

| Slot | Coverage Weight | Notes |
|---|---|---|
| Head | Minor (1 XP share) | |
| Chest | Major (2 XP shares) | |
| Legs | Major (2 XP shares) | |
| Hands | Minor (1 XP share) | |
| Boots | Minor (1 XP share) | |

Coverage weights are candidates for dividing an armor XP budget, separately from deciding what earns that budget. Under this table, 4 Heavy pieces plus a Light helmet give 6 Heavy shares and 1 Light share: **6/7 Heavy and 1/7 Light**. Equal one-share-per-piece allocation would instead give 4/5 and 1/5. Neither allocation is newly adopted. Smaller training shares slow cross-training; they do not decide how much proficiency benefit one off-type piece eventually grants. See [[Skill XP]] and [[Open Questions]].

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
- Set bonuses can compound with concentrated armor training. Keep the small-sizing guardrail so hybrids remain viable; armor XP allocation and proficiency-benefit coverage remain under discussion rather than assuming a tank-only training model.
