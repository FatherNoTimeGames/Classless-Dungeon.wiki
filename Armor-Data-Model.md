[[Home]] > [[Armor Data Model]]

# Armor Data Model

> **Review note:** Coverage weights, armor XP triggers, and the relationship between worn coverage and proficiency benefits are under discussion. Examples below illustrate the older candidate weights/formulas; corrected arithmetic does not adopt them as final rules. See [[Open Questions]].

This page defines the authored properties of every armor item. Armor is the primary source of physical mitigation and the vehicle for Armor Skill proficiency growth. All values below are **provisional starting points** for prototype tuning and live in `TuningConfig` per [[Derived Stats]].

## Authored Properties (Per Item)

Every armor item carries the following authored fields:

- **Armor Type:** Heavy, Medium, or Light. Identifies the relevant proficiency; qualifying armor XP events remain undecided. See [[Skill List]].
- **Slot:** Head, Chest, Legs, Hands, or Boots. Supplies the slot for candidate armor XP coverage weights.
- **Coverage Weight — previous candidate:** Major (Chest, Legs = 2 XP shares) or Minor (Head, Hands, Boots = 1 XP share). Equal shares versus weighted shares are being reconsidered. These are armor-allocation candidates, not the retired encounter-wide Skill XP Pool. See [[Gear Slots & Silhouette]] and [[Open Questions]].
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
- **Units and mixed armor:** The formula above expresses the Heavy proficiency term as percentage points of mitigation, although older prose called it Armor Rating. Do not add a second flat Armor Rating bonus from that wording. Whether and how worn coverage scales proficiency benefits, including Dodge/Health/Anti-Crit from mixed armor, remains undecided; this formula does not settle the benefit from a single off-type piece.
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

Using the exact midpoints of the listed provisional ranges, a full Heavy set totals **64.5 Armor Rating** → 32.25% from gear + 10 percentage points from Heavy Armor 20 = **42.25% physical mitigation** under the displayed formula. A full Light set totals **26 Armor Rating** → **13%** from gear before any other modifiers. These are arithmetic illustrations of the listed ranges, not newly selected armor values or a decision about mixed-armor proficiency scaling.

## Mixed-Set Example (Coverage Weight in Action)

A character wears 4 Heavy pieces (Chest 22, Legs 17, Hands 8, Boots 8 = 55 AR) and 1 Light Helm (3 AR). Total Armor Rating = 58, giving 29% mitigation from gear before the unresolved mixed-armor proficiency contribution. Under the older 2/2/1/1/1 coverage candidate, Heavy has 6 shares and Light has 1: **6/7 Heavy and 1/7 Light** of any eligible armor XP budget. This corrects the former 8/9 and 1/9 arithmetic without selecting final weights or XP events. Training share alone does not determine whether one off-type piece gives a minor or full proficiency benefit. Set bonuses still cap at 4 pieces, so changing a fifth family piece loses no additional set threshold.

## Set Family Bonuses (Armor Only)

The `Set Family Tag` lights up a family's 2/3/4-piece bonuses when that many pieces of one family are worn. Bonuses are authored once per family and are deliberately small (worth less than one Major block swap) so they support an archetype without gating a build. Full rules and guardrails live in [[Gear Slots & Silhouette]] → Set Bonuses via Base Families.

## Armor Proficiencies & Anti-Crit

Because VIT only governs Health, survivability and specialized mitigation are handled by a character's proficiency in their equipped armor type. All armor skills grant a scaling amount of **Anti-Crit** (Crit Reduction) to prevent specialized builds from being instantly deleted by critical strikes.

- **Heavy Armor:** Grants scaling physical mitigation and Anti-Crit. The current formula expresses the skill bonus as mitigation percentage points; see the units/mixed-armor review above.
- **Medium Armor:** Grants scaling **Maximum Health** bonuses and Anti-Crit.
- **Light Armor:** Grants scaling **Evasion (Bonus Dodge Chance)** and Anti-Crit. Enables the Dodge Tank archetype when paired with high AGI, and provides excellent survivability for spellcasters.
