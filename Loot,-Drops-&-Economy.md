[[Home]] > [[Equipment & Build Synergy]] > [[Loot, Drops & Economy]]

# Loot, Drops & Economy

**Status: STRUCTURE LOCKED.** Drop rates, weighting percentages, pity timer thresholds, gold values, salvage yields, and crafting costs are all tuning candidates under the [[Stat Math & Derived Values]] → Tuning Protocol. The structure, rules, and V1 scope below are locked.

This page defines how items reach the player, how the gold economy works, and how crafting fits into the long-term progression loop. It closes out Pillar 3. Hub-side implementation details (crafting bench UI, NPC interactions, faction contracts) will live in [[Hub & Persistence]].

## Design Principles (Recap)

These are inherited from [[Equipment & Build Synergy]] and [[Design Principles]], restated here so the loot system cannot drift from them.

- **Authored-composed loot.** Items are built from reusable affix blocks. The designer authors the blocks; the engine assembles them at drop time within the item's tier budget. There are no random stat ranges (no "+1 to +50 STR"). Every possible drop is mathematically valid because every block is pre-authored.
- **No drop-rate chase.** There are no 0.01% legendary drop rates. The player should never feel like they are pulling a slot machine lever. Pity timers and smart weighting ensure the loop stays fair. (See [[Design Principles]] → Transparency Over Mystery, Manageable Frustration.)
- **Future handcraft freedom.** Bespoke items and signature sets may be authored outside the block system later. This is a design-freedom principle, not a mechanical rule.
- **Relative Delta Rule.** Gear bonuses are small (+1 to +5 per stat). A single upgrade should move a derived stat by roughly 2–5 percentage points or a pool by roughly 5–15%. If loot reads as noise, raise the per-item stat ceiling, not the slot count. (See [[Stat Math & Derived Values]].)
- **Tooltip bubbles.** Item tooltips display block effects in natural language with bubble-highlighted terms (e.g., "Your [Fire Magic] abilities deal +12% damage"). The engine maps those terms to tags internally. The word "tag" never appears in a normal tooltip. (See [[Affixes & Modularity]] → Tooltip Bubbles and Engine Tags.)

## Quality Tiers

Every item belongs to a quality tier. The tier determines the item's point budget (how many affix blocks it can carry), its visual color coding, and its place in the drop and crafting progression.

| Tier | Name | Points | Generator-Legal Compositions | Feel |
|---|---|---:|---|---|
| T0 | Base | 0 | No blocks. Clean shell only. | Crafting blank or early-game filler. |
| T1 | Starter | 1 | 1 Minor | One clean trick. |
| T2 | Standard | 2 | 1 Major · 2 Minor | Solid, unfocused. |
| T3 | Refined | 3 | 1 Major + 1 Minor · 3 Minor | A real build piece. |
| T4 | Notable | 4 | 2 Major · 1 Major + 2 Minor · 4 Minor | Build-defining. |
| T5 | Relic | 5 | 2 Major + 1 Minor · 1 Major + 3 Minor · 5 Minor | The wow-item. |

- **T0 items** are unmodified base shells. They drop to pad loot tables and serve as crafting blanks. A T0 Iron Breastplate has armor rating and a set family tag, but zero affix blocks.
- **Signature blocks** are outside the generator pool. They are manually authored, attachable to any tier, and consume no budget points. A T1 item may carry a hand-placed signature if intentionally designed. Signature blocks are **deferred from V1**.
- **T4 and T5** have a general level gate or expedition-count gate (e.g., T4 items do not drop before Expedition 5 or Character Level 20). Exact gates are tuning candidates.

## The Drop Engine (Bounded Procedural Generation)

When an enemy dies or a chest is opened, the engine generates loot using **bounded procedural generation**. This is not a slot machine. It is a constrained assembly process.

### How a Drop Is Generated

1. **Pick a base shell.** The engine selects from the zone's authored list of base shells (e.g., Iron Sword, Iron Breastplate, Shadowweave Helm). Each zone has a curated list of shells appropriate to its theme and level bracket.
2. **Determine quality tier.** The engine rolls for tier based on the enemy type, zone difficulty, and any active pity timers (see below). Trash enemies favor T1–T2. Elites favor T2–T3. Bosses favor T3–T4. T5 is reserved for endgame content and special drops.
3. **Assemble blocks.** The engine randomly selects affix blocks from the zone's authored block pool, respecting the tier's point budget and the block's slot restrictions. The engine does not roll random values; it picks whole blocks. A T3 chest gets 3 points, so it might get one Major block (2 pts) and one Minor block (1 pt), or three Minor blocks (3 pts).
4. **Apply set family tag.** If the base shell belongs to a set family (e.g., Iron), the item inherits that family tag. Set bonuses activate when enough pieces of the same family are worn. (See [[Affixes & Modularity]] → Set Bonuses via Base Families.)
5. **Deliver.** The item appears in the shared party loot window. (See [[Classless Characters]] → Shared Party Inventory.)

### What the Designer Authors vs. What the Engine Chooses

| Designer authors | Engine chooses at drop time |
|---|---|
| Base shells (name, slot, armor rating / base damage, damage type split, scaling profile, auto-attack speed, set family) | Which shell drops from which enemy |
| Affix blocks (name, tier, scope tags, effect type, effect payload, slot restrictions) | Which blocks are assembled onto the shell |
| Zone loot pools (which shells and blocks are available in each zone) | Quality tier roll (weighted, with pity protection) |
| Tier point budgets | Smart weighting bias (see below) |

The designer controls the menu. The engine controls the order. The player never sees a broken or trash item because every combination is pre-validated.

## Smart Drop Weighting

When a drop is generated, there is a **30–50% chance** (tunable) that the engine biases the block selection toward the party's currently active skills, as reported by the [[Skills & Proficiencies]] per-action XP activity.

- **Example:** If the XP Pool reports the party is actively using Sword, Heavy Armor, and Fire Magic, the engine weights the block pool toward STR/VIT/INT stat blocks, Sword-scoped blocks, Heavy Armor-scoped blocks, and Fire Magic-scoped blocks.
- **The remaining 50–70%** of drops are rolled without bias, pulling randomly from the zone's full curated pool. This preserves surprise and invites off-spec discovery.
- **Party-wide input.** The weighting reads all active party members' skills, not just the selected character. A party with a tank, a mage, and a scout will produce a diverse spread of drops.
- **Not a guarantee.** Smart weighting tilts the odds. It does not guarantee specific blocks or items. The player should feel that the game "understands" their build, not that it is hand-delivering upgrades.
- **Tunable.** The 30–50% range is a starting point. If playtests show drops feeling too random, raise the bias. If drops feel too predictable, lower it. This lives in `TuningConfig`.

## Pity Timers (Bad Luck Protection)

Pity timers ensure the player never goes too long without seeing a meaningful upgrade. They apply to the **general expedition loot table**, not just boss kills.

### How Pity Timers Work

- The engine tracks a per-tier counter for each expedition zone. Every time an item of that tier drops, the counter resets. Every time a kill or chest does *not* drop that tier, the counter increments.
- When the counter hits the tier's threshold, the next drop from that zone is guaranteed to be at least that tier.

| Tier | Pity Threshold (kills/chests without a drop of this tier or higher) | Notes |
|---|---|---|
| T2 | 5 drops | Short leash. Early-game upgrades should feel steady. |
| T3 | 10 drops | Medium leash. Mid-game upgrades should feel earned but not rare. |
| T4 | 15 drops | Long leash. T4 is gated by level/expedition count first, then pity. |
| T5 | 20 drops | Longest leash. T5 is endgame-only. |

- **T4 and T5 gates.** Before pity timers even apply, T4 and T5 items are gated behind a general level threshold or expedition-count threshold (e.g., "T4 items begin dropping after Expedition 5"). Exact gates are tuning candidates.
- **Pity does not override smart weighting.** If the pity timer forces a T3 drop, smart weighting still applies to the block selection within that T3 item.
- **Transparency.** The pity counter is not shown to the player directly (to avoid UI clutter), but the combat log can report "Pity timer triggered: guaranteed T3 drop" when it fires, consistent with [[Design Principles]] → Transparency Over Mystery.

## Base Shell Variants (Scaling Approach)

When the player revisits a zone at a higher level, the gear must still be relevant. We use **authored base shell variants** rather than dynamic zone-level scaling.

- Each set family has tiered base shells for different level brackets.
  - *Example:* The Iron family might have **Iron** (Level 1–10), **Cold-Iron** (Level 15–25), and **True-Iron** (Level 30–40) variants. Each variant has higher base armor rating or base damage, but the same family tag for set bonuses.
- This keeps the authored feel: finding a Cold-Iron Breastplate is a distinct, exciting upgrade, not just the same Iron Breastplate with a hidden number bump.
- The number of variants per family and their level brackets are content-authoring decisions, not system rules. They live in the zone loot pools.
- **Item levels** (the exact numeric scaling of base shells across brackets) are parked pending [[Enemy Design & Threat]], which will define the enemy damage/health curve that gear must keep pace with.

## Set Family Drops

Set families are an armor-only phenomenon (see [[Affixes & Modularity]] → Set Bonuses via Base Families).

- Every armor base shell belongs to a set family (Iron, Shadowweave, Ruby, etc.).
- Set bonuses activate at 2, 3, and 4 pieces worn. A 5th piece of the same family adds no further set bonus.
- Set bonuses are small (worth less than one Major block swap). They support an archetype; they do not gate a build.
- Because set bonuses are tied to the family tag on the base shell, the drop engine does not need special set-drop logic. The player naturally accumulates family pieces by playing a zone that drops that family.
- **Signature sets** (hand-authored multi-item wow effects) are deferred alongside signature blocks.

## The Economy

### Gold

Gold is the primary currency for Hub-side progression and convenience purchases.

**Earning gold:**
- Completing expedition objectives.
- Finding hidden caches in expedition zones.
- Selling unwanted items to the Hub Vendor at a flat, tier-based price (e.g., T1 = 10g, T2 = 25g, T3 = 75g, T4 = 200g, T5 = 500g). Exact values are tuning candidates.

**Spending gold:**
- **Hub upgrades:** Stash expansion, new expedition zone unlocks, Hub Intel upgrades (see [[Hub & Persistence]]).
- **Skill catch-up training:** Instantly training a secondary skill up to 50% of the character's highest skill level (see [[Skills & Proficiencies]] → Hub Catch-Up Mechanics).
- **Hub Vendor refresh:** Paying a "Scout Fee" to force an immediate restock of the vendor's inventory.
- **Recipe purchases:** Buying block recipes and base shell recipes to unlock crafting knowledge (see Hub Crafting below).

Gold is **not** used to buy crafting materials directly. Materials come from gameplay (expedition drops and salvage).

### Salvage

Unwanted composed items (T1–T5) can be broken down at the Hub into **Crafting Scraps**, a generic crafting currency.

- Salvage is the primary way to clean up inventory and turn duplicate or off-spec drops into crafting progress.
- The scrap yield is tier-based (e.g., T1 = 5 scraps, T3 = 30 scraps, T5 = 100 scraps). Exact values are tuning candidates.
- Salvage does not return specific expedition materials. It returns generic scraps only.
- T0 base shells can also be salvaged, but their yield is low (they are already nearly raw materials).

### Expedition Materials

Specific materials drop from enemies, chests, and expedition objectives. These are tied to zones and enemy types, not to character builds.

- *Examples:* Goblin Ears, Ember Cores, Shadowweave Threads, Iron Ingots, Bone Fragments.
- Expedition materials are used in crafting (forging base shells and affix blocks) and in faction contract turn-ins (see [[Hub & Persistence]]).
- Material drop rates and quantities are tuning candidates.
- **No node gathering.** There are no mining nodes or herb bushes in expedition zones. Materials come from combat and exploration rewards, not from stopping to pick plants. This preserves combat pacing (see [[Design Principles]] → Deliberate Pacing).

### Recipes

Recipes unlock crafting knowledge. They are purchased with **Gold** from the Hub Vendor or earned as faction reputation rewards.

- A recipe teaches a Hub crafter NPC how to forge a specific base shell or affix block.
- Buying a recipe does not craft the item. The player still needs the required Crafting Scraps and Expedition Materials.
- This makes Gold a **progression currency** (unlocking knowledge) while Expedition Materials remain the **gameplay currency** (doing the work).
- Recipe prices scale with block tier and complexity. Exact prices are tuning candidates.

## Hub Crafting (Deterministic Composition)

Hub crafting is the **deterministic** counterpart to random drops. Where drops are a surprise, crafting is a plan. The player decides exactly what they want to build and assembles it from known components.

### Crafting Flow

1. **Forge a T0 base shell.** Cost: Crafting Scraps + basic Expedition Materials. Result: a clean base shell of the player's choice (e.g., T3 Cold-Iron Breastplate, 0 blocks).
2. **Forge an affix block.** Cost: Crafting Scraps + specific Expedition Materials (e.g., Ember Cores). Result: a specific, fully authored affix block (e.g., the Emberbrand Major block). The player must know the recipe.
3. **Compose the item.** The player snaps the forged block onto the forged base shell. Result: a complete item (e.g., T3 Cold-Iron Breastplate of Embers). No randomness. No surprise. Exactly what the player planned.

### Static Hub Crafter NPCs

The Hub has three static crafter NPCs: a **Blacksmith** (weapons and heavy armor), a **Tailor** (light and medium armor, cloth, jewelry), and a **Woodworker** (staves, bows, crossbows, shields). These are **not** recruited party members. They are permanent Hub fixtures.

- The player does not swap them out. There is no anxiety about "wasting" a party member on crafting.
- Each crafter has a **Crafting Level** that increases every time the player uses them to forge a base, craft a block, or compose an item.
- Crafting Level gates what the crafter can build:
  - Level 1: T1 and T2 bases and blocks.
  - Level 5: T3 bases and blocks.
  - Level 10: T4 bases and blocks.
  - Level 15: T5 bases and blocks.
- Exact level thresholds are tuning candidates.
- The three crafter specializations (Blacksmith / Tailor / Woodworker) are provisional. The exact split of which item types belong to which crafter will be finalized during Hub implementation.

### Why Crafting Matters

- **Endgame determinism.** Random drops are exciting for discovery and leveling. Crafting is how the player builds their final, optimized gear. The two systems complement each other: drops provide materials and inspiration; crafting provides control.
- **Every drop is useful.** Even a duplicate T2 sword the player doesn't want becomes Crafting Scraps, which become a T4 block for their endgame build. There is no "vendor trash" in the emotional sense; everything feeds progress.
- **Systems mastery reward.** A player who understands the block system, the tag taxonomy, and the crafting flow can plan their build precisely. This is the [[Design Principles]] → Engineering Satisfaction pillar in action.

## Hub Vendor

The Hub Vendor sells a rotating stock of **fully authored items** (complete items with specific blocks already composed, not raw materials).

- **Restock schedule:** The vendor's inventory refreshes automatically on a schedule (e.g., after every 2 completed expeditions). The exact schedule is a tuning candidate.
- **Paid refresh:** The player can pay a Gold "Scout Fee" to force an immediate restock at any time. This is a Gold sink for players who want to check the vendor more often.
- **Inventory composition:** The vendor's stock is a curated, authored list of items appropriate to the player's current progression bracket. It is not randomly generated. The designer controls what can appear.
- **Recipe purchases:** The vendor also sells block recipes and base shell recipes for Gold. These are permanent unlocks, not consumables.

## Factions

Factions are **tabled** for now. They will be designed in [[Hub & Persistence]].

**Current direction (not locked):**
- Three factions (working names: Faction A, Faction B, Faction C).
- Factions are tied to expedition regions and enemy types, not to build archetypes. This prevents tribalism (a mage should not feel locked out of Faction A because Faction A "favors warriors").
- Factions provide expedition contracts that reward Expedition Materials and reputation.
- Faction reputation unlocks unique base shells, exclusive affix blocks, and Hub upgrades.
- Each faction favors a different **universal utility category** that every build wants (e.g., mobility, survivability, resource efficiency), not a damage type or stat. This ensures every build benefits from every faction.
- Exact faction identities, names, reward tables, and reputation curves are deferred to [[Hub & Persistence]].

## V1 Prototype Scope

The V1 prototype tests the core combat loop. Loot and economy are included only in the minimum form needed to validate that items drop, can be equipped, and feed the combat math.

### In V1

- **Drop engine:** Enemies drop 1–2 items on death using bounded procedural generation. Items are T1–T2, assembled from the V1 seed blocks (Keen Edge, Emberbrand, Warden's Focus) and a small pool of authored base shells.
- **Smart weighting:** The 30–50% bias toward the party's per-action skill XP activity is active. Tunable via `TuningConfig`.
- **Salvage:** A simple button in the Hub inventory screen. Destroys the item, adds +10 Crafting Scraps to a global integer. No UI complexity. No per-item breakdown display.
- **Hub Vendor:** A static list of 5 fully authored items, purchasable with Gold. No restock schedule, no paid refresh, no recipes. Just a fixed shop for the prototype.
- **Gold:** Earned by selling items to the vendor (flat tier-based price). Spent at the vendor. No other Gold sinks in V1.
- **T0 base shells:** Drop occasionally from enemies to test the base-shell data model. Not craftable in V1.

### Benched (V2/V3)

- **Hub Crafting Bench:** Forging T0 bases, crafting blocks, and composing items. Requires crafting UI, recipe system, material inventory, and crafter NPC implementation.
- **Factions and Contracts:** Requires faction UI, contract system, reputation tracking, and faction reward tables.
- **Tiered Pity Timers:** V1 uses basic drop rates without pity protection. Pity timers are added once playtest data shows how drop feel lands.
- **Gold-based Recipe Purchasing:** Waits until the Crafting Bench is built.
- **Crafter Leveling:** Static NPCs in V1. Crafting XP and tier gating are added with the Crafting Bench.
- **Paid Vendor Refresh:** V1 vendor is static. Time-based and paid refresh are added once the vendor has a meaningful rotating stock.
- **Signature Blocks and Signature Sets:** Structurally locked, mechanically deferred.
- **Base Shell Variants:** V1 uses a single bracket of base shells. Variants (Iron → Cold-Iron → True-Iron) are added once multiple level brackets exist.

## Parked

- **Item Levels & Scaling:** How base shell numbers (armor rating, base damage) scale across level brackets. Gated on [[Enemy Design & Threat]], which defines the enemy curve gear must keep pace with.
- **DPS Meter / Damage Tracking:** Deferred. The engine must preserve damage attribution (source unit, ability, classification, periodic vs. direct, threat linkage) so a future meter or breakdown tool does not require rebuilding the combat core.
- **Crafting / Reforge:** Structurally designed above. Implementation is a V3 prototype focus.
- **Set Balance Tuning:** Set bonus values and the "less than one Major swap" guardrail need playtest validation once armor sets are in the player's hands.

## Cross-References

- [[Equipment & Build Synergy]] → Design principles, subpage map.
- [[Gear Slots & Silhouette]] → 9-slot layout, coverage weights, jewelry rules.
- [[Weapon Data Model]] → Base damage ranges, damage type splits, scaling profiles, auto-attack speeds.
- [[Armor Data Model]] → Armor rating ranges, mitigation formula, set family tag field.
- [[Affixes & Modularity]] → Block anatomy, point budget, tag taxonomy, set bonuses, V1 seed blocks, tooltip bubbles.
- [[Stat Math & Derived Values]] → Relative Delta Rule, Band Discipline, Tuning Protocol.
- [[Skills & Proficiencies]] → Skill XP Per Action (activity feeds smart weighting), Hub Catch-Up Mechanics (Gold sink).
- [[Classless Characters]] → Shared Party Inventory, stash, gold pool.
- [[Core Stats & Progression]] → Damage types, mitigation classes, stat array.
- [[Status Effects Schema]] → Periodic effect fields (relevant to DoT-scaling blocks).
- [[Hub & Persistence]] → Hub Vendor implementation, Crafting Bench UI, Crafter NPCs, Factions & Reputation (all planned).
- [[Enemy Design & Threat]] → Enemy curve that gates item-level scaling (planned).