[[Home]] > [[Encyclopedia]]

# Encyclopedia

The in-game Encyclopedia is a shared player reference that can be opened at any time. It contains the dungeon map, enemy records, and game-wide catalogs. Entries unlock as their subjects are encountered. [[Cartography]] and [[Hub Intel]] govern progressively richer enemy information and map capabilities.

## Contents and Entry Discovery

| Category | Intended contents | Discovery / progression |
| --- | --- | --- |
| Dungeon map | Explored terrain, routes, entrances/exits, and unlocked enemy/chest markers. | Cartography passively clears fog and unlocks map capabilities. Dynamic-location persistence remains to be designed. |
| Enemies | Identity, stats, abilities, resistances/weaknesses, attack types, boss information/mechanics, and drop tables. | Encounter creates an entry. Capability information unlocks through the Cartography/Intel progression and is recorded according to that progression. Exact stat-disclosure stage remains open. |
| Items | Information about encountered items. | Entry unlocks on encounter. |
| Abilities | Information about encountered abilities. | Entry unlocks on encounter. |
| Skills | Information about encountered skills. | Entry unlocks on encounter. |
| Effects | Information about encountered effects, including statuses. | Entry unlocks on encounter. |
| Other game-wide lists | Additional authored information catalogs as needed. | Follow the encounter-based discovery principle; exact categories remain open. |

Item, ability, skill, and effect catalogs are informational. Seeing an entry does not learn an ability, grant a skill level, unlock a passive, or discover a crafting recipe. Those gameplay permissions belong to their owning systems. Recipe discovery through [[Salvaging]] is a separate progression event.

Define what counts as an encounter for each category. Intel roster previews, vendors, observed enemy abilities, and recovered components must not silently create inconsistent discovery rules.

## Enemy Knowledge

- Encountered enemies are added even before detailed combat knowledge is available.
- Record enemy resistances/weaknesses and attack types as the corresponding progression categories become available and those enemies are encountered.
- Later progression supports ability/boss information, detailed mechanics, and drop-table disclosure. The shared sequence is owned by [[Cartography]].
- Field unlocks reveal information; they do not change enemy behavior or the party's combat capabilities.
- Existing live-combat readability requirements still apply: actionable telegraphs and resolution feedback must remain readable. Persistent reference-field gates must be reconciled with observed ability/effect entries and Perception's immediate inspection.
- Distinguish authored enemy facts from mission-generated values. Enemy stats can vary with party snapshots and mission tuning; a prior encounter's numerical values must not be presented as automatically current.
- Decide retroactive population, current-mission versus reference stat displays, and disclosure of unseen items in unlocked drop tables.

## Availability and Presentation

The player can consult unlocked entries and the map in the Hub or during missions. UI navigation and simulation pause behavior remain to be specified. Access to the Encyclopedia does not bypass fog of war or field-unlock permissions.

## Related Pages

[[Cartography]], [[Hub Intel]], [[Dungeon & Mission Design]], [[Enemy Generation]], [[Skills & Proficiencies]], [[Salvaging]], [[Combat Feedback]]
