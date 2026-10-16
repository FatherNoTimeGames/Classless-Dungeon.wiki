[[Home]] > [[Combat Overview]] > [[Healing & Undead]]

# Healing & Undead

## Healing and Critical Resolution

Resolve the effect's outcome before its critical roll:

| Outcome | Target Anti-Crit |
| --- | --- |
| Healing an ally, including self | Ignored. Use the healer's critical chance. |
| Actual healing of a non-ally, when permitted by the ability | Applies against the healer's critical chance. |
| Damage, including converted Light restoration | Applies as normal for damage, regardless of allegiance. |

Resolve one critical roll for the resulting effect. The existing baseline critical multiplier remains 2.0×; explicit damage-only modifiers retain their authored scope. Direct healing and HoTs follow the same relationship rule. [[Derived Stats]] and [[Combat Resolution]] own the underlying calculations.

## Undead and Magic Schools

The `undead` actor trait applies regardless of allegiance, including friendly undead and necromantic minions.

- **Light Magic:** Restorative Light effects deal **Holy damage** to undead instead of restoring Health. They retain their **WIS-based healing scaling** when converted. This is a target-dependent outcome; ordinary damaging Light abilities keep their authored scaling and damage profile.
- **Damage resolution:** Converted restoration uses normal Holy/Magic Resistance mitigation, target Anti-Crit, and damage threat. It is not also credited as healing or healing threat. Ability costs remain as authored.
- **Dark Magic:** Its healing is exclusive to undead, supporting necromantic minions and undead allies. Individual healing abilities and their values still need authoring.
- **Other schools:** Their undead interactions require their own authored rules. The Light and Dark rules do not automatically change Nature or Blood healing.

Abilities still need explicit legal-target rules. A non-ally is not automatically converted into a damage target because of allegiance. Exact hit/avoidance rules for converted restorative casts, healing-versus-damage bonus matching, coefficients, and V1 test coverage remain to be reviewed before Godot implementation.

## Resurrection and Reagents

Ordinary Light **resurrection** is intended to require a somewhat rare, expensive reagent. This reagent direction does not apply to routine healing; Mending Light retains its current Mana-only cost. The resurrection spell, reagent, quantity, prices, and exact availability are not yet authored.

Late-game necromantic resurrection, undead transformation, repeat-resurrection costs, thematic weaknesses/resistances, and injury consequences remain under discussion in [[Open Questions]] → Hub and Persistence Open Work. No death/downing or injury system is complete yet.
