[[Home]] > [[Hub & Persistence]]

# Hub & Persistence

The Hub is the between-expedition base for party management, equipment, training, information gathering, and trade. This page records the functions specified in the revised project export. Detailed persistence, recovery, and interface rules remain open.

## Core Functions

- **Party Management:** Hire, dismiss, and select the directly controlled character before departure. See [[Classless Characters]].
- **Equipment Management:** Equip and unequip gear and manage the shared party inventory. See [[Equipment & Build Synergy]].
- **Ability Mastery:** Learn discovered abilities and spend Ability Points. This is also available mid-run through the Character Sheet; the Hub is not an exclusive learning gate. See [[Abilities & Spells]].
- **Training Grounds:** Recruits left behind can passively gain Skill XP in a chosen weapon or armor skill. See [[Skills & Proficiencies]].
- **Hub Intel Upgrades:** Gather general information about mission enemies before departure. Perception supplies individual-enemy information in a mission. See [[Skills & Proficiencies]].
- **Vendor / Trade:** Buy and sell equipment and manage the Hub economy. Specific trade interactions remain to be designed; no multiplayer trading system is specified. See [[Loot, Drops & Economy]].

## Party Swapping

Choose the directly controlled character and change the active party in the Hub between expeditions. Do not swap the directly controlled character mid-fight if they die, are downed, or become mind-controlled. Use pause commands and, once implemented, [[Tactical Directives]] to manage the remaining party.

## Snapshot Recalculation

When any active party member is swapped in the Hub, immediately recalculate the Lagging Snapshot using the updated party composition. This is an exception to the normal Expedition N-1 lag for an unchanged party.

- Include inherent stats, gear bonuses, passives, and Skill Levels.
- Exclude temporary buffs, statuses, and runtime modifiers.
- Average the party rather than summing it.
- Retain the Gear Damping Weight (provisional default 0.5).
- Use the updated anchor for the next expedition. Do not change enemies in an ongoing expedition.

Full generation rules live in [[Enemy Design & Threat]]. The capture timeline and running-average window for an unchanged roster remain open.

## Training Grounds

Assign recruits outside the active expedition party to a chosen weapon or armor skill. They gain Skill XP while the active party is away. Training rates and the interaction of idle training with permanent combat-earned growth bonuses require a separate design decision. Paid catch-up limits and earned-versus-bought growth rules remain in [[Skills & Proficiencies]] and [[Stat Math & Derived Values]].

## Prototype Scope

- **V1:** Basic equipment management, shared inventory, selling and buying from a static five-item vendor, and the salvage backend hook. Party combat control is manual.
- **V2:** Tactical Directives, the party-snapshot generator, crafting bench, crafter NPCs, recipes, factions/contracts, vendor refresh, and salvage UI.
- **V3:** Advanced reforge and the later signature layer.

See [[Prototypes]] for the authoritative build scope. Listing a planned Hub function here does not automatically add it to V1.

## Open Design Work

- Save/load schema, versioning, migrations, and recovery.
- Downing, death, injuries, failed-expedition consequences, and loot retention.
- Recruitment and dismissal costs and safeguards.
- Stash/inventory limits and expansion.
- Training rates and permanent-growth treatment.
- Detailed Hub Intel, factions, contracts, reputation, and trade interfaces.
