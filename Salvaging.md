[[Home]] > [[Salvaging]]

# Salvaging

Salvaging is the first **player-owned skill**. It converts unwanted equipment into crafting resources and develops recovery options for existing item components. It supports inventory cleanup and crafting progression.

## Ownership and Purpose

- The player owns the skill and its progression. Its level does not belong to a recruit, the directly controlled character, or a Hub crafter NPC.
- Party changes do not change the player's Salvaging level.
- Salvaging has no direct battle use or consequence. It grants no character combat benefits or permanent stat-growth bonus.
- Player-owned skill progression is excluded from party snapshots and enemy scaling.
- Salvaging does not interact with the character training system, including Training Grounds, idle training, and paid catch-up training.
- Inventory management should remain lightweight. Salvaging should provide convenient cleanup rather than frequent mandatory processing.

Player ownership follows from its shared-inventory operation and usefulness during dungeon runs. Its outputs feed crafting without requiring the player to act directly on a character. Crafting itself remains tied to Hub NPC progression.

## Availability

Salvaging is available in the Hub and between fights during a dungeon expedition, when the party is out of combat. It is unavailable during combat, including while combat is paused. The earlier Hub-only restriction and proposed paused-combat access are superseded. Equipped-item handling remains open.

## Abilities — Meta Progression Passives

Salvaging abilities are player-level meta progression passives. They unlock recovery capabilities or modify the salvage process; they are not combat casts and do not occupy character hotbar or Tactical Directive slots.

Keeping a shell or extracting blocks is an inventory operation enabled by the relevant passive. Selecting recovery outputs does not turn the passive into an activated character ability. Exact passive names, thresholds, values, and acquisition rules remain open.

## Recovery Options

| Option | Intended result | Status |
| --- | --- | --- |
| Basic salvage | Break unwanted equipment into generic Crafting Scraps. | Existing baseline; yields remain tunable. |
| Keep the shell | Recover the item's unmodified T0 shell, retaining its authored weapon/armor properties and applicable family tag without affix blocks. | Higher-level progression direction; unlock threshold open. |
| Extract blocks | Recover affix blocks for later item composition. | Higher-level progression direction; eligibility and unlock thresholds open. |
| Keep shell and extract blocks | Recover both kinds of components when the available options permit it. | Intended possibility; combined recovery rules open. |

Recovery processes the source item once; retained components and scrap outputs must be accounted for in that operation. Exact combinations, quantities, recovery guarantees/chances, and treatment of unselected components remain to be designed. Basic salvage returns generic scraps rather than specific Expedition Materials.

Higher-level shell recovery adds a derived T0 source: a dropped composed item can become a recovered T0 shell. Ordinary enemy and chest equipment drops still begin at T1 under the provisional source baseline.

## Progression and Open Work

**XP source:** Salvaging XP is earned through salvaging itself. It does not require or interact with character training.

**Progression direction:** Favor clear recovery capabilities and predictable outcomes over numerous small percentage bonuses. Basic salvage should be quick, with advanced recovery available when wanted. Detailed output rules remain open.

- Define qualifying salvage events, XP awards, the leveling curve, and any level cap independently of character skill growth and Hand Share XP.
- Set recovery unlock thresholds and item-tier requirements.
- Define recovery of Minor, Major, and Signature blocks, and whether extracted blocks require recipes for later use.
- Choose combinations of scraps, retained shells, and extracted blocks; reconcile them with crafting costs and tier-based salvage yields.
- Define equipped-item handling and a lightweight inventory workflow within the confirmed Hub/between-fights access rule.
- Define passive unlock acquisition, including whether thresholds grant perks automatically or offer choices.
- Assign basic salvage and advanced recovery to prototype milestones.

## Related Pages

[[Skill List]], [[Skills & Proficiencies]], [[Hub Economy & Crafting]], [[Loot Generation]], [[Affixes & Modularity]], [[Open Questions]]
