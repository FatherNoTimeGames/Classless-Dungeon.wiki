[[Home]] > [[Hub & Persistence]]

# Hub & Persistence

The Hub is the between-expedition base for party management, equipment, training, information gathering, recovery, and trade. [[Calendar]] owns the day-based loop; [[Recovery & Injuries]] owns the agreed recovery framework. Detailed persistence and interface rules remain open.

## Core Functions

- **Party Management:** Hire, dismiss, and select the directly controlled character before departure. See [[Classless Characters]].
- **Equipment Management:** Equip and unequip gear and manage the shared party inventory. See [[Equipment & Build Synergy]].
- **Ability Mastery:** Learn discovered abilities and spend the relevant owner's general-use Skill Points. Character purchases are also available mid-run through the Character Sheet; the Hub is not an exclusive character-learning gate. See [[Abilities & Spells]].
- **Training Grounds:** Recruits left behind can passively gain Skill XP in a chosen weapon or armor skill. See [[Skills & Proficiencies]].
- **Hub Intel Upgrades:** [[Cartography]] levels qualify [[Hub Intel]] improvements. The first enemy-focused purchase pair offers Attack Types versus combined Weaknesses/Resistances; both remain learnable. Later forecasts include mission rosters, abilities/boss information, and mechanics. Cartography directly unlocks [[Encyclopedia]] recording independently of purchasing Intel. Intel's owner, leveling, later pairs, and relationship between Skill Points and existing Gold costs remain open.
- **Vendor / Trade:** Buy and sell equipment and manage the Hub economy. Specific trade interactions remain to be designed; no multiplayer trading system is specified. See [[Loot Overview]].
- **Calendar:** Each expedition costs one day; the player can also manually pass days. Recovery and scheduled availability use this shared clock. See [[Calendar]].
- **Triage:** Treat extracted downed characters, injuries, and eligible persistent curses over short, predictable periods. Routine treatment initially costs time only; improvements are purchased separately, without patient-treatment XP. See [[Recovery & Injuries]].
- **Player-Owned Progression:** [[Salvaging]] and [[Cartography]] belong to the player independently of recruits or Hub crafter NPCs, with meta progression passives and no character-training interaction. Salvaging is available in the Hub/between fights; Cartography passively develops map and Encyclopedia knowledge during expeditions. Their detailed progression rules have separate owners.

## Party Swapping

Choose the directly controlled character and change the active party in the Hub between expeditions. Do not swap the directly controlled character mid-fight if they die, are downed, or become mind-controlled. Use pause commands and, once implemented, [[Tactical Directives]] to manage the remaining party.

Five characters is the active-party limit, not the total roster limit. One or more benched characters can support alternative builds, Hub training, and treatment absences. [[Classless Characters]] owns this small-roster direction; no exact total roster cap is selected.

## Mission Progression Reference

At mission launch, use the average character level of the active party as the initial progression reference for enemy presets. Apply the chosen Easy/Normal/Hard profile, with progression calibrated around Normal. Retain that baseline for the full mission, including later spawns.

Party changes affect the next mission's launch calculation. Reserve hires do not affect the active-party average. Gear, passive effects, temporary statuses, player skills, and Encyclopedia material rewards do not directly enter this level-based reference. Historical snapshots, immediate Hub-swap resets, and 0.5 gear/passive damping are retired.

See [[Enemy Generation]] for the accepted plan and open tuning work. Encyclopedia records retain general enemy knowledge rather than exact values from an earlier mission.

## Training Grounds

Assign recruits outside the active expedition party to a chosen weapon or armor skill. They gain Skill XP while the active party is away. Training rates and the interaction of idle training with permanent combat-earned growth bonuses require a separate design decision. Paid catch-up limits and earned-versus-bought growth rules remain in [[Skills & Proficiencies]] and [[Derived Stats]].

## Prototype Scope

- **V1:** Basic equipment management, shared inventory, selling and buying from a static five-item vendor, and the salvage backend hook. Party combat control is manual.
- **V2:** Tactical Directives, the progression-based enemy generator, crafting bench, crafter NPCs, recipes, factions/contracts, vendor refresh, and salvage UI.
- **V3:** Advanced reforge and the later signature layer.

See [[Prototypes]] for the authoritative build scope. Listing a planned Hub function here does not automatically add it to V1.

## Related Pages

[[Classless Characters]], [[Enemy Generation]], [[Hub Economy & Crafting]], [[Open Questions]]
