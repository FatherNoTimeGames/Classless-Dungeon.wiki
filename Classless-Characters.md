[[Home]] > [[Classless Characters]]

# Classless Characters

This page defines the foundational rules for character identity, party management, and progression philosophy. In **Classless Dungeon**, there are no rigid classes. Characters are "blank slate" recruits whose roles emerge entirely from their equipped gear, learned abilities, and stat investments. This creates the core *Investment Dilemma*: players must constantly weigh the value of heavily investing in an established veteran recruit versus hiring and training a new, high-potential prodigy.

## Subpages

- [[Core Stats & Progression]]: Defines the seven core attributes, base stat generation, diminishing returns, and skill-driven stat growth.
- [[Resources: Stamina & Mana]]: Details the dual-resource system, including the martial Stamina pool, the magical Mana pool, and hybrid resource mechanics.
- [[Skills & Proficiencies]]: Outlines how weapon, armor, and magic proficiencies level through use and govern cross-category synergies.
- [[Abilities & Spells]]: Explains the discovery system, ability points (mastery), mid-run leveling, and the active/passive loadout rules.
- [[Stat Math & Derived Values]]

## Direct Control & The Party

While the game features a full party of AI-controlled allies governed by [[Tactical Directives]], the player is the commander on the ground.

- **Hub Swapping:** The player chooses which party member they directly control in the Hub between expeditions. The controlled character cannot be changed during an expedition. See [[Hub & Persistence]] for party management and snapshot recalculation.
- **In-Run Continuity:** If the directly controlled character is killed, downed, or mind-controlled during a run, the player cannot swap to another character mid-fight. The player must rely on the [[RTwP Combat Core]] Pause Commands and their pre-programmed [[Tactical Directives]] to manage the rest of the squad and recover the situation.

## The UI Loadout & The AI Bottleneck

To maintain readability and support the Controller-First design pillar, the UI separates quick-access muscle memory from deep tactical options.

- **The Hotbar (10 Slots):** Characters have a 10-slot hotbar for quick, real-time access to their most frequently used abilities. This is easily mapped using controller trigger and bumper modifiers.
- **The Pause Menu (Full Arsenal):** When the game is paused, the Command Menu grants the player access to **every ability the character has learned**, regardless of whether it is on the hotbar. 
- **The Directive Bottleneck:** While the player has full access to their entire toolkit via the pause menu, the [[Tactical Directives]] system is strictly limited to **10 active directives** per character. This means the AI cannot be programmed to handle every possible situation perfectly. The player must use the pause menu to execute highly specific, situational plays that the AI cannot be trusted to automate, creating a deep, engaging tactical loop.

## Shared Party Inventory

Equipment and expedition loot are managed through a shared party inventory. The Hub supports equipping and unequipping gear; pause-menu item commands draw from that shared inventory. Selling, salvage, and crafting are defined in [[Loot, Drops & Economy]]. Inventory capacity, stash expansion details, and item access restrictions remain to be specified in [[Hub & Persistence]].
