[[Home]] > [[Hub & Persistence]]

# Hub & Persistence

The Hub is the between-expedition base for party management, equipment, training, information gathering, and trade. The functions below define the current Hub scope. Detailed persistence, recovery, and interface rules remain open.

## Core Functions

- **Party Management:** Hire, dismiss, and select the directly controlled character before departure. See [[Classless Characters]].
- **Equipment Management:** Equip and unequip gear and manage the shared party inventory. See [[Equipment & Build Synergy]].
- **Ability Mastery:** Learn discovered abilities and spend the relevant owner's general-use Skill Points. Character purchases are also available mid-run through the Character Sheet; the Hub is not an exclusive character-learning gate. See [[Abilities & Spells]].
- **Training Grounds:** Recruits left behind can passively gain Skill XP in a chosen weapon or armor skill. See [[Skills & Proficiencies]].
- **Hub Intel Upgrades:** [[Cartography]] levels qualify [[Hub Intel]] improvements. The first enemy-focused purchase pair offers Attack Types versus combined Weaknesses/Resistances; both remain learnable. Later forecasts include mission rosters, abilities/boss information, and mechanics. Cartography directly unlocks [[Encyclopedia]] recording independently of purchasing Intel. Intel's owner, leveling, later pairs, and relationship between Skill Points and existing Gold costs remain open.
- **Vendor / Trade:** Buy and sell equipment and manage the Hub economy. Specific trade interactions remain to be designed; no multiplayer trading system is specified. See [[Loot Overview]].
- **Player-Owned Progression:** [[Salvaging]] and [[Cartography]] belong to the player independently of recruits or Hub crafter NPCs, with meta progression passives and no character-training interaction. Salvaging is available in the Hub/between fights; Cartography passively develops map and Encyclopedia knowledge during expeditions. Their detailed progression rules have separate owners.

## Party Swapping

Choose the directly controlled character and change the active party in the Hub between expeditions. Do not swap the directly controlled character mid-fight if they die, are downed, or become mind-controlled. Use pause commands and, once implemented, [[Tactical Directives]] to manage the remaining party.

## Snapshot Recalculation

The existing rule resets snapshot history and immediately recalculates the Lagging Snapshot when an active party member is swapped in the Hub. This is an exception to the unchanged party's two-mission history: the next mission normally uses the mission-before-last snapshot (Mission N-2).

- Include inherent stats, gear bonuses, permanent character passives, and Skill Levels.
- Exclude temporary buffs, statuses, and runtime modifiers.
- Average the party rather than summing it.
- Retain the Gear Damping Weight (provisional default 0.5).
- Use the updated anchor for the next expedition. Do not change enemies in an ongoing expedition.
- Exclude player meta progression and Encyclopedia material rewards.

The immediate Hub-swap rule is under review because equipment changes can manipulate the recalculated anchor. Departure-only recalculation, stat-change triggers, and equipment-history safeguards are discussion options, not selected replacements. Snapshot capture timing and history initialization after a reset remain open. Full generation rules live in [[Enemy Generation]]. Encyclopedia enemy records must distinguish persistent authored knowledge from snapshot-dependent mission values.

## Training Grounds

Assign recruits outside the active expedition party to a chosen weapon or armor skill. They gain Skill XP while the active party is away. Training rates and the interaction of idle training with permanent combat-earned growth bonuses require a separate design decision. Paid catch-up limits and earned-versus-bought growth rules remain in [[Skills & Proficiencies]] and [[Derived Stats]].

## Prototype Scope

- **V1:** Basic equipment management, shared inventory, selling and buying from a static five-item vendor, and the salvage backend hook. Party combat control is manual.
- **V2:** Tactical Directives, the party-snapshot generator, crafting bench, crafter NPCs, recipes, factions/contracts, vendor refresh, and salvage UI.
- **V3:** Advanced reforge and the later signature layer.

See [[Prototypes]] for the authoritative build scope. Listing a planned Hub function here does not automatically add it to V1.

## Related Pages

[[Classless Characters]], [[Enemy Generation]], [[Hub Economy & Crafting]], [[Open Questions]]
