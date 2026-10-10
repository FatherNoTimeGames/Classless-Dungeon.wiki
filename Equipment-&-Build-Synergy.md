[[Home]] > [[Equipment & Build Synergy]]

# Equipment & Build Synergy

This pillar defines how items are authored, how they plug into the combat math, and how loot interacts with the classless build system. Equipment is the primary reward loop and the primary vehicle for build expression.

## Design Principles

- **Authored-Composed Loot.** Items are handcrafted, composed from reusable affix blocks that tag ability categories. No procedural RNG rolls. No drop-rate chase. The "modularity" lives in the design blocks, not in random number generators. (See [[Affixes & Modularity]].)
- **Future Handcraft Freedom.** Once the game is mostly built and functional, bespoke items or sets may be authored outside the block system to satisfy a specific build idea. This is a design-freedom principle, not a mechanical rule.
- **Damage Scaling Lives on the Item.** Every weapon uses a 70/30 stat split authored per item. The skill's Growth Split is canonical and independent. (See [[Skill List]] and [[Stat Math & Derived Values]].)
- **Lean Silhouette.** 9 slots total. Each slot's contribution must register as meaningful under the Relative Delta Rule. (See [[Gear Slots & Silhouette]].)
- **GCD and Auto-Attack Are Orthogonal.** The GCD governs activated abilities, consumables, and items. Auto-attacks run on an independent per-weapon timer. Neither system affects the other. (See [[RTwP Combat Core]].)

## Subpages

- [[Gear Slots & Silhouette]]: The 9-slot layout, coverage weights, and the Relative Delta implication.
- [[Weapon Data Model]]: Base damage ranges, damage type splits, 70/30 stat scaling, auto-attack speed, and the damage formula.
- [[Armor Data Model]]: Armor Rating, mitigation layers, coverage weights, and how armor pieces interact with Heavy/Medium/Light proficiency.
- [[Affixes & Modularity]]: The authored-composed affix block system, block tagging, and cross-category synergy rules.
- [[Loot, Drops & Economy]]: Drop tables, item levels, vendor/trade systems, and the gold economy. *(Downstream of the affix system.)*
- [[Item Levels & Scaling]]: How gear item-level tracks the enemy curve. *(Parked pending [[Enemy Design & Threat]].)*