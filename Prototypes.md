[[Home]] > [[Prototypes]]

# Prototypes

This page tracks the scope, goals, and feature sets for each major prototype build of **Classless Dungeon**. Prototypes are designed to validate specific pillars of the game before moving on to content expansion. 

Features listed under "Benched" for a specific prototype are fully designed in the wiki but intentionally excluded from that build's Godot scope to maintain focus.

## V1 Prototype: The Math & Mechanics Sandbox

**Goal:** Prove the core combat math, RTwP feel, resource flow, and basic loot loop. 
**Party Control:** Manual only. The player controls all party members directly via the hotbar and pause menu. No Tactical Directives.

### In Scope (Must Build)
*   **RTwP Combat Core:** Global Cooldown (1.2s), independent Auto-Attack toggle (hotbar bindable), Hit Resolution (Accuracy/Dodge/Parry/Block/Armor/MR), Threat generation, and Pause Commands.
*   **Stealth & Movement:** Auto-attack suppression, stealth-breaking rules (breaks on damage dealt/taken), and movement continuity.
*   **Skills & Abilities:** 9 specific Skills (Sword, Bow, 1-Handed, Shield, Heavy Armor, Light Armor, Fire Magic, Light Magic, Perception) and their 27 associated V1 Abilities (3 per skill).
*   **Resources:** Stamina and Mana pools, regeneration, and cantrip/heavy-hitter cost balancing. (Dodge/Parry/Block cost 0 Stamina).
*   **Status Effects:** Periodic effects (Burn, Bleed), mitigation modifiers (Fortify, Aura of Warding), and control states (Stun, Slow, Stealthed, Marked).
*   **V1 Enemy Dummies:** Four hand-authored test enemies (Ironclad Brute, Ember Caster, Skittering Swarm, Pack Alpha) with fixed flat stats for deterministic math validation. The snapshot generator is not used in V1.
*   **Loot Drop Engine:** Bounded procedural generation. Enemies drop T1/T2 items assembled from the 3 V1 seed blocks (Keen Edge, Emberbrand, Warden's Focus) and basic base shells. Pure random rolls from the curated pool.
*   **Basic Hub Economy:** 
    *   **Hub Vendor:** Static list of 5 fully authored items purchasable with Gold.
    *   **Gold:** Earned by selling items; spent at the vendor.
    *   **Salvage (Backend Hook Only):** A debug button to destroy an item and increment a global "Scraps" integer. No UI, just testing the data hook for V2.

### Benched (Wait for V2/V3)
*   Tactical Directives (V1 is strictly manual control).
*   Smart Drop Weighting (Requires Skill XP backend tracking; benched to V2).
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
*   **Party Snapshot Enemy Generator:** Running average of party Effective Stats (inherent + gear + passives, no buffs), frozen at expedition load, with archetype multipliers, zone tier multipliers, and Gear Damping Weight.
*   **Hub Crafting Bench:** 
    *   Forge T0 Base Shells using Scraps + basic Materials.
    *   Forge Affix Blocks using Scraps + specific Expedition Materials.
    *   Deterministic composition (snapping blocks to shells).
*   **Crafter NPCs:** Static Blacksmith, Tailor, and Woodworker NPCs with Crafting XP and Tier-gating (Level 1 = T1/T2, Level 5 = T3, etc.).
*   **Factions & Contracts:** Factions A, B, and C. Expedition contracts that reward specific Expedition Materials and Reputation.
*   **Recipe System:** Purchasing block/shell recipes with Gold to unlock crafting knowledge.
*   **Smart Drop Weighting:** 30–50% drop bias toward the party's per-action skill XP activity.
*   **Pity Timers:** Bad luck protection on the general loot table (T2 at 5 drops, T3 at 10 drops, etc.).
*   **Vendor Refresh:** Time-based restocking and Gold-paid "Scout Fee" forced refreshes.
*   **Base Shell Variants:** Introduction of higher-tier base shells (e.g., Cold-Iron, Shadowweave) for higher-level zones.
*   **Salvage UI:** Full player-facing interface for breaking down loot into Crafting Scraps.

### Benched (Wait for V3)
*   Signature blocks and Signature sets.
*   Full skill/ability expansion (V2 still relies heavily on the V1 skill matrix, plus a few new additions to test AI).
*   Advanced crafting/reforge mechanics.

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