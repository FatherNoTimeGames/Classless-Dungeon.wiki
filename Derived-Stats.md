[[Home]] > [[Derived Stats]]

# Derived Stats

**Status: PROVISIONAL TUNING BASELINE.** Every number on this page is a starting value for prototype validation, not a locked rule. Changes require playtest evidence or explicit co-designer agreement.

Derived combat and resource values use Effective Stats and relevant proficiencies. Numeric conversions and caps are provisional tuning baselines; exceptions and conflicts remain explicit.

Automatic armor proficiency benefits will depend on equipped armor-type coverage. The exact counting rule and per-coverage values are not yet defined. The Light Dodge and armor Anti-Crit entries below preserve numeric per-skill reference baselines pending that formula; they are not complete mixed-armor calculations or grants of full benefit from one piece. See [[Armor Data Model]] and [[Open Questions]].

## Derived Stat Conversions

| Derived value | Formula, cap, and exceptions |
| --- | --- |
| Dodge Chance | AGI × 1.5, plus Light Armor proficiency at 0.5% per skill level. Cap: 75% total. |
| Critical Strike Chance | LCK × 3. Cap: 75%, reduced by the target's Anti-Crit. |
| Critical Multiplier | 2.0×, uniform across physical attacks, spells, DoTs, and HoTs. |
| Maximum Health | 50 + VIT × 10 + Level × 5. |
| Maximum Mana | 50 + INT × 10. |
| Mana Regeneration | 1 + WIS × 0.4 per second. |
| Magic Resistance | WIS × 1.5. Cap: 40% total for the WIS blanket component. Specific elemental resistances from gear, passives, or statuses are added per element, and each element's total resistance is capped at 75%. |
| Accuracy | Equal to the relevant Skill Level, plus flat modifiers from gear/statuses. Trades 1:1 against Dodge. Final hit chance clamped 5–95%. |
| Anti-Crit | 0.25% per armor skill level (all armor types), plus explicit gear and passives. |
| Block Chance | Base Block Chance from the equipped Shield, plus modifiers from abilities, gear, or passives. Cap: 30% total. |
| Block Mitigation | Base 30%, plus Shield Support Skill at +1% per skill level (max +20% at skill level 20), plus gear/passive/ability modifiers. Permanent sources soft cap at 60%. Absolute hard cap is 75%. Temporary long-cooldown abilities may exceed the 60% soft cap up to the 75% hard cap. |

## Related Pages

[[Core Stats & Progression]], [[Combat Resolution]], [[Tuning & Validation]]
