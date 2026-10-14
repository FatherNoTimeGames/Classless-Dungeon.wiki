[[Home]] > [[Cartography]]

# Cartography

Cartography is a **player-owned skill** focused on passively clearing dungeon-map fog of war and recording expedition knowledge. Its meta progression passives expand the map and [[Encyclopedia]], qualify the player for [[Hub Intel]] upgrades, and eventually allow alternative player-chosen dungeon entrances.

## Ownership and Main Function

- Progression belongs to the player independently of recruits and Hub NPCs. It does not interact with character training, character stat growth, or party-snapshot enemy scaling.
- Cartography passively records exploration and clears fog of war on the dungeon map. Discovered geography persists across missions in the same fixed dungeon. Exact reveal range and discovery triggers remain open.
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

Enemy entries are encounter-based. Unlocking a category permits the relevant information to be recorded; whether earlier encounters are populated retroactively or require another encounter remains open. Recorded enemy stats use general profiles, potentially at archetype granularity, rather than frozen exact values from a prior mission. Precise presentation and the stat-disclosure stage remain open.

## Additional Meta Passives

- Show treasure chests on the map outside fog of war first, then inside fog of war at a later unlock.
- At higher levels, allow the player to choose alternative entrances for a dungeon where the current mission permits them. Exact level, entrance-discovery, and mission-eligibility requirements remain open.
- Further passives can be authored later; these directions do not assign additional tiers or values.

## Persistent Geography and Current Mission Markers

Dungeon geography is fixed, while placements, objectives, and active entrances/exits vary by mission. Preserve terrain discovery and previously cleared fog across missions in that dungeon. Apply unlocked enemy/chest markers to the current mission's placements rather than replaying old coordinates. See [[Dungeon & Mission Design]].

Previously charted areas do not prove that an old enemy or chest is still there. Define marker precision and update frequency, including whether positions are live or last-known during the current mission. Revealing an enemy or chest icon inside fog does not by itself define whether the surrounding terrain also becomes revealed.

Perception is character-owned detection of traps, false walls, and similar environmental features. Cartography handles the shared map and retained knowledge. Exact rules for recording detected features, persistent secret-route knowledge, and changing trap placements remain open.

## Remaining Decisions

- Cartography XP sources, repeat-discovery rules, leveling curve, and cap.
- Numeric Cartography prerequisites and Intel upgrade costs.
- Whether recording permissions unlock from Cartography level alone or also require acquiring the qualified Intel upgrade.
- Stable map-area identity, retained discovery, and changing mission placements/route availability.
- Initial visibility, retroactive entry updates, stat disclosure, and recording triggers.
- Enemy/chest marker detail, update frequency, and terrain-reveal interaction.
- Entrance unlocks and mission restrictions.
- Recording environmental discoveries from character Perception in [[Skills & Proficiencies]].
- Prototype milestones; this design does not automatically add the full system to V1 or V2.

## Related Pages

[[Encyclopedia]], [[Hub Intel]], [[Dungeon & Mission Design]], [[Skill List]], [[Hub & Persistence]], [[Open Questions]]
