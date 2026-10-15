[[Home]] > [[Open Questions]]

# Open Questions

## Editorial Findings Requiring Review

This page consolidates existing open work and editorial findings. A finding identifies a conflict or missing specification; it does not approve a mechanical change. Unresolved disputed values remain in their source-derived sections and the preserved baseline. Accepted resolutions are recorded separately below.

**Documentation workflow:** Keep active design discussion in the conversation. Reread the relevant current documentation before recommending rules. Consolidate settled decisions when a topic is ready or the user requests a checkpoint; do not repeatedly rewrite active topics with provisional recommendations. Deferred questions may be recorded here.

### E02 — T0 Sources and V1 Salvage — Partially Resolved

**Resolved portion — provisional baseline:** T0 equipment comes from crafting and vendors; higher-level [[Salvaging]] is also intended to recover T0 shells from composed gear. Ordinary enemy and chest equipment drops begin at T1. Source restrictions and recovery thresholds remain open to tuning. See [[Loot Generation]] and [[Hub Economy & Crafting]].

**Superseded example:** Occasional T0 enemy drops were previously included to test the base-shell data model. The current source baseline replaces that example.

**Salvaging direction:** The player owns the skill independently of party characters and Hub crafter NPCs. It is available in the Hub and between fights during dungeon runs; active and paused combat use are excluded. It has no direct battle use or consequence and no interaction with character training. Abilities are meta progression passives, with higher-level shell retention and/or block extraction intended. The earlier Hub-only restriction is superseded.

**XP and progression:** Per-source-item XP is the provisional baseline for qualifying found and crafted sources: individual and batch processing give equal totals, and multiple recovered outputs or analysis within one item's operation do not multiply its XP. Crafted origin alone does not exclude Salvaging XP. Generous partial recovery leaves a meaningful net material cost to training through repeated crafting/salvage without tagging salvaged materials. Progression should favor clear recovery capabilities and predictable outcomes, while keeping basic inventory cleanup quick and advanced recovery optional. Item analysis is integrated into Salvaging as the primary crafting-recipe discovery route.

**Resolved prototype scope:** V1 tests item destruction and scrap output through a debug operation. V2 introduces player-facing Salvaging, basic recipe discovery, crafting, and crafter progression. V3 adds advanced reforge/composition features. Crafter NPC implementation is not required in V1. See [[Prototypes]].

**Remaining decisions:** Define equipped-item handling, other XP eligibility/amounts, passive pairs and Skill Point income/costs, generous partial recovery rates/rounding, recipe-ingredient recovery eligibility/unlocks, discovery thresholds/outputs, and advanced recovery milestones. Define recovery/component XP event boundaries and tune XP against net resource costs; no origin tracking is required solely for XP exclusion. Paired purchases use the player's own point pool. General tier salvage examples remain T1=5, T3=30, T5=100; numerical outputs remain tunable. V1 test output does not establish final yields. See [[Salvaging]].

**Retired scope proposal:** The appended loot scope previously specified a V1 Hub inventory salvage button giving +10 Scraps per item. That player-facing scope and fixed-output example are superseded by the debug-only V1 operation; V2 owns player-facing Salvaging.

**Source pages:** `Prototypes.md`, `Loot,-Drops-&-Economy.md`.

### E05 — Armor coverage arithmetic

Listed weights sum to 7 (1+2+2+1+1), not 9. Four Heavy pieces excluding a Light head have weight 6, so the corresponding shares are 6/7 and 1/7 rather than 8/9 and 1/9. This is a candidate arithmetic correction, not a change to the listed weights.

**Source pages:** `Gear-Slots-&-Silhouette.md`, `Armor-Data-Model.md`.

### E06 — Armor midpoint arithmetic

The listed Heavy midpoints total 64.5 AR, not approximately 56; Heavy skill 20 gives 42.25% mitigation, not 38%. Light midpoints total 26 AR, not approximately 23; with no Heavy bonus this gives 13%, not 11.5%. Preserve the existing tables and select corrected examples separately.

**Source pages:** `Armor-Data-Model.md`.

### E07 — Growth reference mathematics

The displayed closed form is a continuous approximation to the discrete per-level recurrence and omits skill bonuses. With base STR 8 and nine level-ups, the recurrence gives approximately 12.7635, the displayed closed form 12.6918, and the reference table 13.1. Specify the meaning of t and regenerate an approved table; do not call all three exact.

**Source pages:** `Stat-math-&-Derived-Values.md`.

### E08 — Stat headroom wording

Core stats have no hard cap, while upgrade-feel text describes Inherent Stats as capping around 25–30. Proposed wording: a provisional reference band rather than a maximum. Keep permanent growth and the long-term scaling intent intact.

**Source pages:** `Core-Stats-&-Progression.md`, `Stat-math-&-Derived-Values.md`.

### E09 — Gear-damping advice — Superseded

The old 0.5 gear/passive damping and its reversed tuning advice belong to the retired effective-stat snapshot approach. They are not active tuning rules under the accepted party-level reference. The prior specification and numerical examples are preserved in [[Retired Party Snapshot Scaling]].

**Original source pages:** `Enemy-Design-&-Threat.md`.

### E10 — Historical snapshot timing and gear safeguards — Superseded

The two-mission history, mission-before-last anchor, roster-swap resets, and proposed stat-change triggers are retired. Capture timing, reset-slot initialization, and defenses against manipulating those historical gear averages no longer need resolution for the current plan. Preserve these ideas as historical reference in [[Retired Party Snapshot Scaling]], not current requirements.

**Accepted replacement:** Shared actor attributes and derived formulas, authored enemy presets, average active-party character level at launch as the initial progression reference, and Easy/Normal/Hard challenge/reward profiles. Keep the launch baseline for the whole mission, including later spawns. See [[Enemy Generation]].

**Remaining work:** Author preset/progression formulas and rank traits; tune Normal against expected equipment/skills; then tune Easy/Hard health, damage, and rewards. Define progression brackets, fractional averages, incomplete parties, large party level spreads, and handling of mission/zone modifiers. Test whether differing permanent skill-driven growth makes character level an inadequate reference before adding any inherent-stat rating input. No numeric difficulty/reward multipliers are selected.

**Original source pages:** `Enemy-Design-&-Threat.md`, `Prototypes.md`, `Hub-&-Persistence.md`.

### E11 — Cap precedence and guaranteed hits

Universal cap statements coexist with Parry Mastery and Evasion Mastery cap increases. The hit text says no attack guarantees a hit, while Strong Strike and unavoidable AoE do. Define ordinary caps/clamps and explicitly authored exceptions, including whether a guaranteed hit bypasses only Dodge or additional layers.

**Source pages:** `RTwP-Combat-Core.md`, `Ability-List.md`, `Affixes-&-Modularity.md`.

### E12 — Damage immunity and leashing

The ordinary damage-type rule forbids 100% immunity; leashing explicitly grants temporary damage immunity. Preserve both and describe the leash reset as an explicit noncombat exception if agreed.

**Source pages:** `RTwP-Combat-Core.md`, `Core-Stats-&-Progression.md`, `Enemy-Design-&-Threat.md`.

### E13 — Strong Strike XP exception

Strong Strike still grants weapon-only XP, while the general provisional hand-share model includes support skills. Decide whether it remains an explicit exception and whether modifying a later auto-attack creates a separate XP event.

**Source pages:** `Ability-List.md`, `Abilities-&-Spells.md`, `Skills-&-Proficiencies.md`.

### E14 — Armor XP after the encounter-pool retirement

The per-action model is agreed, but armor, magic, and utility XP event/allocation rules remain open. Armor pages still refer to Skill XP Pool distribution. Retain their coverage weights as an authoring baseline; do not invent when armor XP is awarded.

**Source pages:** `Skills-&-Proficiencies.md`, `Armor-Data-Model.md`, `Gear-Slots-&-Silhouette.md`, `Glossary.md`.

### E15 — Pity counter semantics

The prose resets on that tier, while the table says that tier or higher. It also mixes kills/chests and item drops; V1 can drop 1–2 items per enemy. Define reset comparison, counting event, threshold boundary, and progression-gated counters.

**Source pages:** `Loot,-Drops-&-Economy.md`.

### E16 — Set membership and jewelry slots

Armor family tags are optional in the schema but every armor shell belongs to a family in loot text. Jewelry is listed as Amulet/Ring slots while allowing two of either. Clarify required-versus-optional family membership and generic jewelry-slot representation. Weapons and jewelry remain excluded from armor set bonuses.

**Source pages:** `Armor-Data-Model.md`, `Gear-Slots-&-Silhouette.md`, `Affixes-&-Modularity.md`, `Loot,-Drops-&-Economy.md`.

### E17 — Staff catalog wording

The weapon default is a melee-delivered 100% Magic Staff. Other catalogs/examples describe Blunt/Magic. Distinguish the default from explicitly authored variants rather than silently changing damage classification or the canonical growth split.

**Source pages:** `Skill-List.md`, `Weapon-Data-Model.md`, `Skills-&-Proficiencies.md`, `Abilities-&-Spells.md`.

### E18 — Warding mitigation operation

Warding is represented as magic_damage_taken -5% but explained as additive resistance counting toward each element's 75% cap. Specify the operation and generic-magic behavior so it cannot become an accidental extra multiplicative layer.

**Source pages:** `Buffs-List.md`, `Ability-List.md`, `Status-Effects-Schema.md`.

### E19 — Tag vocabulary and status ownership

Some status examples use magic while the classification vocabulary uses magical. Preserve existing identifiers until a registry/migration decision. Define multi-source Refresh ownership, periodic snapshot-versus-dynamic scaling, and Marked source-specific attribution.

**Source pages:** `Abilities-&-Spells.md`, `Affixes-&-Modularity.md`, `Status-Effects-Schema.md`, `Debuffs-List.md`.

### E20 — GCD and cooldown values

Concurrent GCD/personal cooldowns are agreed. 1.2 seconds remains the recorded GCD baseline; 1.0 is proposed. Reduced-GCD Skirmisher's Cut and existing movement/interrupt/counter exceptions need explicit review. The roughly one-minute guideline is not a hard cap; forced stealth's earlier 3–5 minute estimate remains under review.

**Source pages:** `RTwP-Combat-Core.md`, `Prototypes.md`, `Ability-List.md`.

### E21 — Documentation status and missing plans

Some pages describe content as implemented or fully designed even though the game checkout currently contains only a README and detailed Directives/persistence remain open. Proposed editorial wording uses specified/scoped, and missing art/item-level pages are explicit outlines rather than invented complete designs.

**Source pages:** `Prototypes.md`, `Ability-List.md`, `Home.md`, `Tactical-Directives.md`, `Hub-&-Persistence.md`.

### E22 — V1 ability count

The original estimate was 27 skill catalog entries. Removing Scrutiny leaves 26 previously specified entries and one unfilled Perception Level 1 detection slot; older Perception Level 2 entries also need review. Strong Strike still appears under both Sword and Bow. Distinguish authored entries, planning slots, and unique implementations when estimating work.

**Source pages:** `Prototypes.md`, `Ability-List.md`.

### E23 — Bare hands and support-skill descriptions

The latest provisional hand-share table awards bare hands Dual Wield XP and fist-weapon/empty-hand Fencer XP. Older support descriptions say Dual Wield levels with two 1H weapons and Fencer with a 1H weapon or Unarmed plus an empty off-hand. Align the catalog with the distinction between an equipped fist weapon and virtual unarmed hands, while keeping the hand-share baseline provisional.

**Source pages:** `Skill-List.md`, `Skills-&-Proficiencies.md`, `Gear-Slots-&-Silhouette.md`.

### E24 — Universal ability skill-scope identity

Borrowed Axe abilities retain Axe affix identity while training the equipped weapons. Universal Strong Strike has several weapon-skill unlock paths. Specify its authored scope identity and same-axis matching behavior so its multiple unlock paths do not accidentally create conflicting affix requirements.

**Source pages:** `Ability-List.md`, `Abilities-&-Spells.md`, `Affixes-&-Modularity.md`.

## Resolved Editorial Findings

### E04 — Randomness terminology — Resolved

**Resolution:** Drops randomly select and combine legal authored components. Each component has fixed authored values without an additional random strength roll; those values can be flat, percentage-based, or mechanical effects. Crafting is deterministic. Replace the ambiguous blanket statement that there are no procedural RNG rolls.

**Original source pages:** `Equipment-&-Build-Synergy.md`, `Affixes-&-Modularity.md`, `Loot,-Drops-&-Economy.md`.

### Stat Modifier Progression and Recycling — Direction Established

Progression magnitude is separate from quality budget and Minor/Major cost. Stronger standard variants replace weaker future drops as progression advances; discovering the improved recipe replaces its weaker output when craftable. Owned equipment and loose blocks never upgrade automatically. Straightforward stat recipe improvements retain ingredient types, with quantities tunable, and use plain effect labels rather than requiring decorative names.

Obsolete loose blocks can be recycled toward newer recipes with generous partial material recovery. Crafted items/blocks can grant ordinary qualifying-source Salvaging XP. Partial recovery makes repeated crafting/salvaging resource-funded training; no salvaged-material tag is adopted. Exact recovery outputs, rates, eligibility, unlocks, progression thresholds, and drop-pool mappings remain open. No separate direct block-upgrade system is selected. See [[Affixes & Modularity]], [[Hub Economy & Crafting]], and [[Salvaging]].

### Equipment Access and Recruitment — Direction Established

Acquired gear has no character-level, attribute, class, or proficiency equip gates. Slot/hand compatibility and ability-use requirements remain. Gear helps recruit catch-up without replacing personal skill/ability progression; validate mixed-level-party scaling accordingly.

Party establishment/recruitment is primarily an early/mid-game consideration; building an army or repeatedly replacing veterans is not the intended focus. Constrain starting-stat totals through a fixed budget or narrow range so recruits offer different strengths rather than universally superior rolls. Exact totals/distribution, compatibility with the preserved 3–10 per-stat / minimum-28 baseline, and the strength of role-optimal candidates remain to be determined. See [[Classless Characters]] and [[Core Stats & Progression]].

### E03 — Crafting and crafter scope — Resolved

**Resolution:** V1 validates item destruction and scrap output through a debug operation. V2 implements player-facing Salvaging, basic recipe discovery, the crafting bench, and crafter NPC progression. V3 adds advanced reforge/composition features. Crafter NPC implementation is not required in V1; advanced Salvaging recovery milestones remain open.

**Superseded statements:** Static crafter presence in V1 is not a prototype requirement. Older notes deferring all crafting/composition to V3 apply only to the advanced features; they do not defer the V2 basic loop. The duplicate loot-page scope has been consolidated in [[Prototypes]].

**Original source pages:** `Prototypes.md`, `Loot,-Drops-&-Economy.md`, `Affixes-&-Modularity.md`.

### E01 — Smart Drop Weighting — Removed

**Resolution:** Remove smart drop weighting from the game and every prototype scope. Drops use authored pools and item-generation constraints without adapting to the party's skills, XP activity, equipment, or current builds. See [[Loot Generation]].

**Rationale:** The full party has five characters, and hybrids and varied builds should be viable. Favoring skills already in use could reinforce established builds and steer the player away from discovering new combinations.

**Retired proposal:** The old design gave each drop a tunable 30–50% chance to favor blocks matching the party's active skill XP activity, with the remaining 50–70% selected without that bias. Sword, Heavy Armor, and Fire Magic activity could favor STR/VIT/INT and those skill-scoped blocks. Its conflicting V1/V2 placement is superseded by removal. Quality-tier pity protection remains separate from build suitability.

**Original source pages:** `Prototypes.md`, `Loot,-Drops-&-Economy.md`.

### Enemy Inspection — Scrutiny Removed

Scrutiny is removed. Its retired behavior was a 0-cost, 10-second-cooldown active reveal of target resistances, vulnerabilities, and immunities. Perception remains character-owned with a trap, false-wall, and similar environmental-detection direction. Replacement ability details and review of older marking/combat abilities remain open.

### Dungeon Geography and Recorded Enemy Stats — Direction Established

Dungeon geography is fixed; placements, objectives, and active entrances/exits vary by mission. Previously discovered geography persists. Recorded enemy stats should be general, potentially archetype-based for readability, rather than exact cached mission numbers. Profile format and disclosure stages remain open.

## Cartography, Encyclopedia, and Intel Open Work

The working progression and encountered-entry rules are recorded in [[Cartography]], [[Encyclopedia]], and [[Hub Intel]]. Remaining design decisions include:

- Stable area identity and current-mission placement/entrance/exit data, with retained map discovery.
- Exact Cartography XP events/awards and repeat rules, levels, caps, and numeric Intel prerequisites/costs. The direction is meaningful discoveries, distinct mission objectives, and new enemy knowledge beyond first-time terrain.
- Evidence requirements for eligible retroactive updates from retained encounters; a forced repeat encounter is not the baseline.
- Intel's progression owner, leveling/XP method, later passive pairs, thresholds, point income/costs, and their relationship to existing Gold upgrades. The first enemy-focused pair is Attack Types versus bundled Weaknesses/Resistances; either can be purchased first and both remain learnable.
- Enemy-stat disclosure milestones and general/archetype profile labels and granularity.
- Current versus last-known map markers, their detail, and whether markers reveal surrounding terrain.
- Encounter definitions, Intel previews of unseen enemies, and undiscovered items in revealed drop pools. Early records include observed drops; later progression reveals complete pools/quality information.
- Globally encountered ability/effect entries versus gated enemy capability associations, while preserving actionable combat telegraphs and feedback.
- How Perception's environmental detections are recorded on the shared map, including fixed secrets and variable trap placements.
- When existing boss-based derived-stat previews become available under the new boss-information gates.
- Alternative entrance prerequisites, mission restrictions, and chest-marker unlocks.
- Prototype scope and always-accessible Encyclopedia UI/pause behavior.

Cartography directly unlocks recording. Intel upgrades govern pre-mission forecasts; purchasing Intel is not a recording requirement. The early Intel pair allows either Attack Types or defensive information first. Cartography's own pairings and recording thresholds and Intel's later pairs remain open.

## Shared Ability Progression — Remaining Work

[[Abilities & Spells]] owns the shared model: starting abilities/functions enable use and XP; character purchases begin with a pair at level 2; paired choices should extend to every skill where practical, including player and Hub crafting skills. All abilities remain learnable, subject to availability and point cost. Skill Points are general-use per owner, never transferred between owners.

Define player/Hub point sources, income relative to ability availability, purchase costs, skill-specific pairs and thresholds, and crafting-perk versus recipe/build-permission boundaries. Preserve Strong Strike's level 1 introduction and the default magic spells. Its weapon-only XP and guaranteed-hit interactions remain separate open findings E13 and E11.

## Encyclopedia Lore and Material Rewards — Remaining Work

Lore text expands automatically alongside entry knowledge: encounter descriptions first, related blurbs with later fields such as attack types. This is complementary information, not a separate Lore skill or aesthetic/story reward track.

Encyclopedia progress grants a small, bounded material-gain benefit, with most value earned through ordinary exploration and milestone progress rather than mandatory completion. It is excluded from the party-level enemy-scaling reference. Define milestones, eligible materials/sources, chance versus quantity, values, stacking, and the ceiling. No damage or XP bonus is adopted. See [[Encyclopedia]].

## Telegraph Invariance — Remaining Interaction Review

No skill or other mechanic modifies telegraphs. Intel and knowledge progression cannot change their live presentation. Existing cast-time and 2-Handed AoE-radius modifiers need reconciliation with truthful attack indicators; do not silently alter those existing mechanics or display inaccurate telegraphs. See [[Combat Feedback]], [[Skill List]], and [[Affixes & Modularity]].

## Dungeon and Mission Open Work

Multiple routes, entrances, exits, and different mission experiences within fixed dungeon geography are the direction in [[Dungeon & Mission Design]], with Blackrock Depths as a structural reference. Placements, objectives, and active entrances/exits vary. Mission eligibility, authoring, and arrival/departure rules remain open.

## Affix Concepts and Deferred Work

- **Damage conversion details.** Physical-to-magic, magic-to-elemental, and related conversion effects are conceptual only. They are deferred until the ability/equipment balance pass.
- **Club and Staff damage splits.** Whether Club defaults to Blunt/Magic, whether Staff defaults to Blunt/Magic, and how those splits interact with STR/WIS/INT scaling belong in [[Weapon Data Model]], not this page.
- **LCK damage identity.** LCK is currently treated as a Critical Strike modifier, not a damage classification. True damage is not planned for V1.
- **DPS meter.** Deferred. However, the engine must preserve damage attribution, source, classification, periodic vs. direct origin, and threat linkage so a future meter or breakdown tool does not require rebuilding the combat core.
- **Advanced crafting / reforge.** V3 scope. Basic forging/composition, recipes, and crafter progression are V2 scope; see [[Prototypes]].
- **Ability tagging pass.** After this page is settled, the same tag vocabulary can be applied to [[Ability List]] entries so abilities, affix blocks, and future gear effects speak the same language.

## Enemy Open Questions

- **Enrage timers:** See [[Enemy Behavior]].
- **Enemy crit defaults:** currently enemies do not crit unless authored. Whether generated Anti-Crit or crit chance becomes standard for elites/bosses is a tuning question.
- **Enemy LCK:** none. Luck remains a player-side stat.
- **Search behavior depth:** how long enemies investigate last-known positions while all targets are Stealthed. Prototype-level detail.
- **Boss CC Meter visibility:** visible live bar and its relationship to Cartography/Intel boss-mechanic information remain a UI decision. The older Perception-reveal option is superseded by its environmental-detection direction.

## Hub and Persistence Open Work

- Save/load schema, versioning, migrations, and recovery.
- Persistence of player-owned skill progression, including Salvaging, independently of party membership.
- Downing, death, injuries, failed-expedition consequences, and loot retention.
- Recruitment and dismissal costs and safeguards.
- Constrained total recruit base-stat budget/distribution, early/mid-game party-establishment focus, and mixed-level scaling with unrestricted acquired equipment.
- Stash/inventory limits and expansion.
- Training rates and permanent-growth treatment.
- Numeric Hub Intel upgrade requirements/costs and its interfaces; factions, contracts, reputation, and trade interfaces.

## Loot and Crafting Deferred Work

- **Item Levels & Scaling:** How base shell numbers (armor rating, base damage) scale across level brackets. Gated on [[Enemy Overview]], which defines the enemy curve gear must keep pace with.
- **DPS Meter / Damage Tracking:** Deferred. The engine must preserve damage attribution (source unit, ability, classification, periodic vs. direct, threat linkage) so a future meter or breakdown tool does not require rebuilding the combat core.
- **Crafting / Reforge:** The existing structure is documented in [[Hub Economy & Crafting]]. V2 implements the basic loop; V3 extends it with advanced reforge/composition features. See [[Prototypes]].
- **Set Balance Tuning:** Set bonus values and the "less than one Major swap" guardrail need playtest validation once armor sets are in the player's hands.

## Directive Authoring Open Work

The established rules define the philosophy, slot limit, and pause override. Evaluation priority, scheduling, condition/action schemas, target selection, retry rules, conflict handling, and the editing UI are not yet specified. Do not infer those rules from the existence of ten slots.
