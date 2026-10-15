[[Home]] > [[Prototypes]]

# Prototypes

> **Review note:** The appended loot-page scope still conflicts with the main roadmap on salvage and crafter scope. These conflicts are retained and flagged in [[Open Questions]].

This page tracks the scope, goals, and feature sets for each major prototype build of **Classless Dungeon**. Prototypes are designed to validate specific pillars of the game before moving on to content expansion.

Features listed under "Benched" are excluded from that build's Godot scope. Some have only a documented direction; their implementation details remain open.

Smart drop weighting is removed from all prototype scopes. Drop selection does not adapt to the party's current builds. See [[Loot Generation]].

**Provisional T0 availability:** T0 equipment comes from crafting and vendors, with higher-level [[Salvaging]] intended to recover shells from composed gear. Ordinary enemy and chest equipment drops begin at T1. This remains open to tuning. Crafting is deferred from V1; Salvaging's first prototype appearance and advanced recovery milestones remain open.

[[Salvaging]] is a player-owned skill with no direct battle use or consequence. The conflicting V1 salvage scope below remains unresolved; the new progression direction does not assign advanced recovery to a prototype yet.

**New cross-system design:** Salvaging includes item analysis as the primary recipe-discovery route and uses provisional per-source-item XP with equal individual/batch totals. [[Cartography]], [[Encyclopedia]], [[Hub Intel]], and [[Dungeon & Mission Design]] now define exploration/knowledge progression and multiple routes/entrances. Their complete implementation milestones remain open; documenting these systems does not automatically add them to an existing prototype.

## V1 Prototype: The Math & Mechanics Sandbox

**Goal:** Prove the core combat math, RTwP feel, resource flow, and basic loot loop.
**Party Control:** Manual only. The player controls all party members directly via the hotbar and pause menu. No Tactical Directives.

### In Scope (Must Build)
*   **RTwP Combat Core:** Global Cooldown (1.2s), independent Auto-Attack toggle (hotbar bindable), Hit Resolution (Accuracy/Dodge/Parry/Block/Armor/MR), Threat generation, and Pause Commands.
*   **Stealth & Movement:** Auto-attack suppression, stealth-breaking rules (breaks on damage dealt/taken), and movement continuity.
*   **Skills & Abilities:** 9 scoped Character Skills (Sword, Bow, 1-Handed, Shield, Heavy Armor, Light Armor, Fire Magic, Light Magic, Perception). The catalog now has 26 previously specified entries and a Perception Level 1 detection slot pending design. Perception's detection direction and V1 test requirements need review; three slots per skill is a planning structure, not a claim that every ability is authored.
*   **Resources:** Stamina and Mana pools, regeneration, and cantrip/heavy-hitter cost balancing. (Dodge/Parry/Block cost 0 Stamina).
*   **Status Effects:** Periodic effects (Burn, Bleed), mitigation modifiers (Fortify, Aura of Warding), and control states (Stun, Slow, Stealthed, Marked).
*   **V1 Enemy Dummies:** Four hand-authored test enemies (Ironclad Brute, Ember Caster, Skittering Swarm, Pack Alpha) with fixed flat stats for deterministic math validation. The progression-based generator is not used in V1; these fixed derived-value fixtures are a testing exception to the shared-stat enemy framework.
*   **Loot Drop Engine:** Bounded procedural generation. Enemies drop T1/T2 items assembled from the 3 V1 seed blocks (Keen Edge, Emberbrand, Warden's Focus) and basic base shells. Pure random rolls from the curated pool.
*   **Basic Hub Economy:**
    *   **Hub Vendor:** Static list of 5 fully authored items purchasable with Gold.
    *   **Gold:** Earned by selling items; spent at the vendor.
    *   **Salvage (Backend Hook Only):** A debug button to destroy an item and increment a global "Scraps" integer. No UI, just testing the data hook for V2.

### Benched (Wait for V2/V3)
*   Tactical Directives (V1 is strictly manual control).
*   Hub Crafting Bench & Salvage UI.
*   Factions, Contracts, and Reputation.
*   Tiered Pity Timers (V1 uses basic drop rates).
*   Recipe purchasing and Crafter NPC leveling.
*   Signature blocks and Signature sets.
*   Base Shell Variants (V1 uses a single level bracket of base shells).

---

## V2 Prototype: The AI & Hub Loop

**Goal:** Prove autonomous party behavior, the deterministic crafting loop, and long-term Hub progression.
**Party Control:** Autonomous. The player programs party behavior via Tactical Directives and issues tactical overrides via Pause Commands.

### In Scope (Must Build)
*   **Tactical Directives:** Condition/Action logic slots, threat evaluation, and autonomous ability usage.
*   **Progression-Based Enemy Generator:** Shared actor attributes and combat formulas with authored enemy presets. Average active-party character level at mission launch supplies the initial progression reference; Easy/Normal/Hard adjust challenge and rewards around Normal. Freeze the selected baseline for the whole mission, including later spawns. Historical snapshots, roster resets, and gear/passive damping are retired. Curves, traits, difficulty values, and rewards remain tuning work in [[Enemy Generation]].
*   **Hub Crafting Bench:**
    *   Forge T0 Base Shells using Scraps + basic Materials.
    *   Forge Affix Blocks using Scraps + specific Expedition Materials.
    *   Deterministic composition (snapping blocks to shells).
*   **Crafter NPCs:** Static Blacksmith, Tailor, and Woodworker NPCs with Crafting XP and Tier-gating (Level 1 = T1/T2, Level 5 = T3, etc.).
*   **Factions & Contracts:** Factions A, B, and C. Expedition contracts that reward specific Expedition Materials and Reputation.
*   **Recipe System:** Recipe knowledge for NPC crafting. Salvaging analysis is the primary discovery route; how much of that loop ships in V2 remains open. Gold purchases are a secondary source.
*   **Pity Timers:** Bad luck protection on the general loot table (T2 at 5 drops, T3 at 10 drops, etc.).
*   **Vendor Refresh:** Time-based restocking and Gold-paid "Scout Fee" forced refreshes.
*   **Base Shell Variants:** Introduction of higher-tier base shells (e.g., Cold-Iron, Shadowweave) for higher-level zones.
*   **Salvage UI:** Full player-facing interface for breaking down loot into Crafting Scraps.

### Benched (Wait for V3)
*   Signature blocks and Signature sets.
*   Full skill/ability expansion (V2 still relies heavily on the V1 skill matrix, plus a few new additions to test AI).
*   Advanced crafting/reforge mechanics.

### Idle Functionality Review Checkpoint

Continue the main prototype sequence. Reconsider optional idle functionality during V2 once Tactical Directive-controlled combat, progression-based enemy generation, and the basic loot/equipment loop work together. This is a decision checkpoint, not a commitment to implement idle gameplay or build a separate game.

Before that decision, use the ordinary prototypes and controlled tests to evaluate whether average party level predicts difficulty reliably across different skill histories, permanent growth, and equipment strengths. Answering that question does not depend on idle gameplay.

At the checkpoint, assess whether idle functionality would provide enough testing, learning, and play value to justify its development cost, using the main game's existing modules and content data. Its scope and timing remain undecided until that review.

---

## V3 Prototype: Content, Polish & Endgame

**Goal:** Full game loop, advanced mechanics, endgame build diversity, and art/audio integration.

### In Scope (Must Build)
*   **Signature Layer:** Introduction of manually authored Signature blocks, Signature sets, and Bespoke items.
*   **Full Skill & Ability Expansion:** Rolling out the remaining weapon types (Axe, Dagger, Whip, etc.), magic schools (Frost, Lightning, Shadow, Blood, Dark, Nature), and utility skills.
*   **Advanced Crafting:** Reforge mechanics, hub-side composition tweaking.
*   **Full Enemy Roster:** Boss mechanics, CC thresholds, enemy Tactical Directives, and vulnerability/resistance matrices.
*   **Art & Audio Pass:** PS1-style aesthetic implementation, telegraph readability, combat log audio cues, and atmospheric sound design.
*   **Item Levels & Scaling:** Finalizing the mathematical curves that tie base shell stats to the enemy threat curve.

## Loot Page Scope Statements — Conflict Retained

The V1 prototype tests the core combat loop. Loot and economy are included only in the minimum form needed to validate that items drop, can be equipped, and feed the combat math.

### In V1

- **Drop engine:** Enemies drop 1–2 items on death using bounded procedural generation. Items are T1–T2, assembled from the V1 seed blocks (Keen Edge, Emberbrand, Warden's Focus) and a small pool of authored base shells.
- **Salvage:** A simple button in the Hub inventory screen. Destroys the item, adds +10 Crafting Scraps to a global integer. No UI complexity. No per-item breakdown display.
- **Hub Vendor:** A static list of 5 fully authored items, purchasable with Gold. No restock schedule, no paid refresh, no recipes. Just a fixed shop for the prototype.
- **Gold:** Earned by selling items to the vendor (flat tier-based price). Spent at the vendor. No other Gold sinks in V1.
- **T0 base shells:** Available through authored vendor stock under the provisional source baseline; excluded from enemy and chest drops. Not craftable in V1.

### Benched (V2/V3)

- **Hub Crafting Bench:** Forging T0 bases, crafting blocks, and composing items. Requires crafting UI, recipe system, material inventory, and crafter NPC implementation.
- **Factions and Contracts:** Requires faction UI, contract system, reputation tracking, and faction reward tables.
- **Tiered Pity Timers:** V1 uses basic drop rates without pity protection. Pity timers are added once playtest data shows how drop feel lands.
- **Secondary Gold-based Recipe Purchasing:** Waits until the Crafting Bench is built. Primary recipe discovery is now analysis through Salvaging; its prototype milestones remain open.
- **Crafter Leveling:** Static NPCs in V1. Crafting XP and tier gating are added with the Crafting Bench.
- **Paid Vendor Refresh:** V1 vendor is static. Time-based and paid refresh are added once the vendor has a meaningful rotating stock.
- **Signature Blocks and Signature Sets:** Structurally locked, mechanically deferred.
- **Base Shell Variants:** V1 uses a single bracket of base shells. Variants (Iron → Cold-Iron → True-Iron) are added once multiple level brackets exist.
