[[Home]] > [[Cartography]]

# Cartography

Cartography is a **player-owned skill** focused on passively clearing dungeon-map fog of war and recording expedition knowledge. Its meta progression passives expand the map and [[Encyclopedia]], qualify the player for [[Hub Intel]] upgrades, and eventually allow alternative player-chosen dungeon entrances.

## Ownership and Main Function

- Progression belongs to the player independently of recruits and Hub NPCs. It does not interact with character training, character stat growth, or party-snapshot enemy scaling.
- Cartography passively records exploration and clears fog of war on the dungeon map. Exact reveal range, discovery triggers, and persistence across missions remain open.
- Its abilities are meta progression passives that unlock information and map capabilities. They do not create character combat casts.
- The Encyclopedia remains accessible at any time. Cartography's passive map/recording behavior is separate from Salvaging's Hub/between-fights access restriction.
- Combat-capability unlocks here concern **knowledge about enemy capabilities**, not granting enemies new attacks or granting characters combat abilities.

## Shared Progression with Hub Intel

Cartography levels are prerequisites for improving Hub Intel. Intel upgrades expand pre-mission knowledge, while Cartography adds the related recording and map capabilities. The following sequence records the proposed progression order; **stage numbers are not skill levels**. Exact Cartography thresholds, Intel costs, and upgrade acquisition rules remain open.

| Stage | Hub Intel presentation | Cartography / Encyclopedia capability |
| --- | --- | --- |
| Initial | No Intel information. | Basic passive fog clearing. Encountered enemies receive entries; advanced capability fields remain locked. |
| 1 | General enemy damage-type resistances and weaknesses. | Record that information for each specific enemy as it is encountered after the category is unlocked. |
| 2 | General enemy attack types. | Record attack-type information for specific enemies as they are encountered. |
| 3 | Specific enemies expected on the selected mission, shown at mission select. | Show enemies on the map in areas whose fog was cleared in previous missions. Current positions and map-memory rules require the dynamic-location design below. |
| 4 | Enemy abilities and boss information. | Show enemies on the map inside fog of war. The corresponding enemy-recording details must follow the Encyclopedia's field-unlock rules. |
| 5 | Detailed boss mechanics. | Add drop tables to enemy Encyclopedia entries. |

Enemy entries are encounter-based. Unlocking a category permits the relevant information to be recorded; whether earlier encounters are populated retroactively or require another encounter remains open. Enemy-stat disclosure is an intended Encyclopedia category, but its precise unlock stage and representation are not yet assigned.

## Additional Meta Passives

- Show treasure chests on the map outside fog of war first, then inside fog of war at a later unlock.
- At higher levels, allow the player to choose alternative entrances for a dungeon where the current mission permits them. Exact level, entrance-discovery, and mission-eligibility requirements remain open.
- Further passives can be authored later; these directions do not assign additional tiers or values.

## Dynamic Locations and Map Memory — Open Design

Map locations are not assumed to be static. Persistent knowledge and fog discovery must be reconciled with the current mission's layout, entrances, enemies, and treasure placements. The layout-versus-placement variability distinction remains to be clarified in [[Dungeon & Mission Design]].

Previously charted areas must not be treated as evidence that an old enemy or chest still occupies its previous coordinate. Define how charted locations match the current layout, how current enemy/chest markers are revealed, and whether marker information is live or last-known. Revealing an enemy or chest icon inside fog does not by itself define whether the surrounding terrain also becomes revealed.

## Remaining Decisions

- Cartography XP sources, repeat-discovery rules, leveling curve, and cap.
- Numeric Cartography prerequisites and Intel upgrade costs.
- Whether recording permissions unlock from Cartography level alone or also require acquiring the qualified Intel upgrade.
- Persistence of fog clearing when layouts or placements change.
- Initial visibility, retroactive entry updates, stat disclosure, and recording triggers.
- Enemy/chest marker detail, update frequency, and terrain-reveal interaction.
- Entrance unlocks and mission restrictions.
- Interaction with character Perception abilities in [[Skills & Proficiencies]].
- Prototype milestones; this design does not automatically add the full system to V1 or V2.

## Related Pages

[[Encyclopedia]], [[Hub Intel]], [[Dungeon & Mission Design]], [[Skill List]], [[Hub & Persistence]], [[Open Questions]]
