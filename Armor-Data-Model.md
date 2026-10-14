[[Home]] > [[Armor Data Model]]

# Armor Data Model

> **Review note:** The midpoint and mixed-set XP examples contain arithmetic discrepancies. See [[Open Questions]]. Original values are retained rather than silently corrected.

This page defines the authored properties of every armor item. Armor is the primary source of physical mitigation and the vehicle for Armor Skill proficiency growth. All values below are **provisional starting points** for prototype tuning and live in `TuningConfig` per [[Derived Stats]].

## Authored Properties (Per Item)

Every armor item carries the following authored fields:

- **Armor Type:** Heavy, Medium, or Light. Determines which Armor Skill levels on use. See [[Skill List]].
- **Slot:** Head, Chest, Legs, Hands, or Boots. Determines coverage weight for Skill XP Pool distribution.
- **Coverage Weight:** Major (Chest, Legs = 2 XP shares) or Minor (Head, Hands, Boots = 1 XP share). Governs how mixed-type armor sets split Armor Skill XP. See [[Gear Slots & Silhouette]] and [[Skills & Proficiencies]].
- **Armor Rating:** Flat physical mitigation value authored per item. Feeds the mitigation formula below.
- **Set Family Tag (optional):** a thematic family id (iron, steel, shadowweave, …) enabling armor set bonuses when multiple pieces of the same family are worn (2/3/4 pieces). Weapons carry no set family tag; jewelry carries no set bonus (see [[Gear Slots & Silhouette]] → Set Bonuses via Base Families).

## Mitigation Formula

```
Physical Mitigation % = (Total Armor Rating / 2) + (Heavy Armor Skill Level × 0.5)
```

- Cap: 75%.
- `Total Armor Rating` is the sum of Armor Rating from all 5 equipped armor pieces plus any flat Armor Rating bonuses from affixes, buffs, or abilities (e.g., Fortify's +40).
- The Heavy Armor Skill Level term means a character in Heavy Armor mitigates more than the same gear worn by a character in Medium Armor (who gets no skill bonus). This is the proficiency tax: wearing Heavy without training it is strictly worse.
- Medium Armor grants scaling Maximum Health (not Armor Rating). Light Armor grants scaling Evasion/Dodge (not Armor Rating). These are skill-level benefits, not item-level benefits. An armor piece's type tag determines which skill it feeds; the skill's level determines the bonus.
- Mitigation **blocks** (see [[Affixes & Modularity]]) read in derived % and are added on top of the formula output, then clamped to 75% — they never back-solve into Armor Rating. The raw Total Armor Rating is surfaced transparently in the hover breakdown (see [[Combat Feedback]] → Derived-Stat Tooltips).

## What Armor Pieces Do NOT Carry (Inherently)

- **Anti-Crit:** Granted by the Armor Skill (0.25% per skill level, all types). An armor piece may carry Anti-Crit as an **affix block**, but it is not an inherent armor property.
- **Specific Elemental Resistances:** Granted exclusively by affix blocks, passives, or status effects. Not inherent to any armor type.
- **Stat Bonuses:** Granted by affix blocks (+STR, +AGI, etc.), not inherent to the armor piece itself.
- **Dodge / Health / Armor Rating from type:** The type tag (Heavy/Medium/Light) determines which skill levels. The skill's level determines the benefit. The item does not directly grant Dodge or Health based on its type.

## Armor Piece Anatomy (Summary)

```
[Inherent Shell]
  ├── Armor Type: Heavy / Medium / Light
  ├── Slot: Head / Chest / Legs / Hands / Boots
  ├── Coverage Weight: Major (2) / Minor (1)  [derived from slot]
  ├── Armor Rating: flat value (e.g., 12)
  └── Set Family Tag: optional (armor only)

[Affix Blocks] (0–N composed per item, authored, within the item's point budget)
  ├── Stat bonus (e.g., +2 STR)
  ├── Specific resistance (e.g., +10% Fire Resist)
  ├── Anti-Crit (e.g., +2% Crit Reduction)
  ├── Mitigation in derived % (e.g., "Physical damage taken −5%")
  ├── Utility effect (e.g., "Reduce Stamina cost of Shield abilities by 5%")
  └── ...any block from the [[Affixes & Modularity]] library
```

## Default Armor Rating Ranges (Provisional)

| Slot | Coverage | Heavy | Medium | Light |
|---|---|---|---|---|
| Head | Minor (1) | 8–12 | 5–8 | 2–5 |
| Chest | Major (2) | 18–25 | 12–18 | 6–12 |
| Legs | Major (2) | 14–20 | 9–14 | 5–10 |
| Hands | Minor (1) | 6–10 | 4–7 | 2–4 |
| Boots | Minor (1) | 6–10 | 4–7 | 2–4 |

A full Heavy set at mid-range values yields ~56 Armor Rating → 28% from gear + 10% from Heavy Armor 20 = **38% physical mitigation**. A full Light set yields ~23 → 11.5% + 0% (no Heavy skill) = **11.5%**, compensated by Light Armor's Dodge bonus. The tradeoff is readable.

## Mixed-Set Example (Coverage Weight in Action)

A character wears 4 Heavy pieces (Chest 22, Legs 17, Hands 8, Boots 8 = 55 AR) and 1 Light Helm (3 AR). Total Armor Rating = 58. Mitigation = 29% + Heavy skill bonus. The Light Helm feeds Light Armor at 1/9 of the armor XP pool (1 minor share out of 4 major + 1 minor = 9 total shares). Heavy Armor gets 8/9. The single off-type piece is a minor optimization, not an exploit — and because set bonuses cap at 4 pieces, swapping a 5th family piece for a better block costs no set value.

## Set Family Bonuses (Armor Only)

The `Set Family Tag` lights up a family's 2/3/4-piece bonuses when that many pieces of one family are worn. Bonuses are authored once per family and are deliberately small (worth less than one Major block swap) so they support an archetype without gating a build. Full rules and guardrails live in [[Gear Slots & Silhouette]] → Set Bonuses via Base Families.

## Armor Proficiencies & Anti-Crit

Because VIT only governs Health, survivability and specialized mitigation are handled by a character's proficiency in their equipped armor type. All armor skills grant a scaling amount of **Anti-Crit** (Crit Reduction) to prevent specialized builds from being instantly deleted by critical strikes.

- **Heavy Armor:** Grants scaling **Armor Rating** (Physical Mitigation) and Anti-Crit.
- **Medium Armor:** Grants scaling **Maximum Health** bonuses and Anti-Crit.
- **Light Armor:** Grants scaling **Evasion (Bonus Dodge Chance)** and Anti-Crit. Enables the Dodge Tank archetype when paired with high AGI, and provides excellent survivability for spellcasters.
