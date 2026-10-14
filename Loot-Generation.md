[[Home]] > [[Loot Generation]]

# Loot Generation

This page owns quality tiers, drop assembly, weighting, pity, shell variants, and set-family drops. Structure is documented as locked in the source; numeric values are tuning baselines. V1 scope conflicts are retained for review in [[Open Questions]].

## Loot & Progression Hooks

- Enemy rank and archetype feed the zone loot pool tier weights ([[Loot Overview]]): trash favors T1–T2, elites T2–T3, bosses T3–T4.
- Skill XP is awarded per qualifying action, rather than generated from defeated enemies at encounter end. Any enemy rank/difficulty modifiers to action XP remain tuning work; do not reuse the old post-combat pool rule. See [[Skills & Proficiencies]].
- Base Shell Variants and Item Levels must respect the Gear Damping Weight: gear that pulls the party ahead also raises the snapshot partially, so item-level curves and damping must be tuned together ([[Item Levels & Scaling]], parked).

## Design Principles (Recap)

These are inherited from [[Equipment & Build Synergy]] and [[Design Principles]], restated here so the loot system cannot drift from them.

- **Authored-composed loot.** Items are built from reusable affix blocks. The designer authors the blocks; the engine assembles them at drop time within the item's tier budget. There are no random stat ranges (no "+1 to +50 STR"). Every possible drop is mathematically valid because every block is pre-authored.
- **No drop-rate chase.** There are no 0.01% legendary drop rates. Pity timers and smart weighting limit arbitrary drop frustration. (See [[Design Principles]] → Transparency Over Mystery, Manageable Frustration.)
- **Future handcraft freedom.** Bespoke items and signature sets may be authored outside the block system later. This is a design-freedom principle, not a mechanical rule.
- **Relative Delta Rule.** Gear bonuses are small (+1 to +5 per stat). A single upgrade should move a derived stat by roughly 2–5 percentage points or a pool by roughly 5–15%. If loot reads as noise, raise the per-item stat ceiling, not the slot count. (See [[Derived Stats]].)
- **Tooltip bubbles.** Item tooltips display block effects in natural language with bubble-highlighted terms (e.g., "Your [Fire Magic] abilities deal +12% damage"). The engine maps those terms to tags internally. The word "tag" never appears in a normal tooltip. (See [[Ability Tags & Authoring]] → Tooltip Bubbles and Engine Tags.)

## Quality Tiers

Every item belongs to a quality tier. The tier determines the item's point budget (how many affix blocks it can carry), its visual color coding, and its place in the drop and crafting progression.

| Tier | Name | Points | Generator-Legal Compositions | Feel |
|---|---|---:|---|---|
| T0 | Base | 0 | No blocks. Clean shell only. | Crafting blank or early-game filler. |
| T1 | Starter | 1 | 1 Minor | One clean trick. |
| T2 | Standard | 2 | 1 Major · 2 Minor | Solid, unfocused. |
| T3 | Refined | 3 | 1 Major + 1 Minor · 3 Minor | A real build piece. |
| T4 | Notable | 4 | 2 Major · 1 Major + 2 Minor · 4 Minor | Build-defining. |
| T5 | Relic | 5 | 2 Major + 1 Minor · 1 Major + 3 Minor · 5 Minor | High-impact Relic item. |

- **T0 items** are unmodified base shells. They drop to pad loot tables and serve as crafting blanks. A T0 Iron Breastplate has armor rating and a set family tag, but zero affix blocks.
- **Signature blocks** are outside the generator pool. They are manually authored, attachable to any tier, and consume no budget points. A T1 item may carry a hand-placed signature if intentionally designed. Signature blocks are **deferred from V1**.
- **T4 and T5** have a general level gate or expedition-count gate (e.g., T4 items do not drop before Expedition 5 or Character Level 20). Exact gates are tuning candidates.

## The Drop Engine (Bounded Procedural Generation)

When an enemy dies or a chest is opened, the engine generates loot using **bounded procedural generation**. Assembly is constrained by curated pools and item budgets.

### How a Drop Is Generated

1. **Pick a base shell.** The engine selects from the zone's authored list of base shells (e.g., Iron Sword, Iron Breastplate, Shadowweave Helm). Each zone has a curated list of shells appropriate to its theme and level bracket.
2. **Determine quality tier.** The engine rolls for tier based on the enemy type, zone difficulty, and any active pity timers (see below). Trash enemies favor T1–T2. Elites favor T2–T3. Bosses favor T3–T4. T5 is reserved for endgame content and special drops.
3. **Assemble blocks.** The engine randomly selects affix blocks from the zone's authored block pool, respecting the tier's point budget and the block's slot restrictions. The engine does not roll random values; it picks whole blocks. A T3 chest gets 3 points, so it might get one Major block (2 pts) and one Minor block (1 pt), or three Minor blocks (3 pts).
4. **Apply set family tag.** If the base shell belongs to a set family (e.g., Iron), the item inherits that family tag. Set bonuses activate when enough pieces of the same family are worn. (See [[Gear Slots & Silhouette]] → Set Bonuses via Base Families.)
5. **Deliver.** The item appears in the shared party loot window. (See [[Classless Characters]] → Shared Party Inventory.)

### What the Designer Authors vs. What the Engine Chooses

| Designer authors | Engine chooses at drop time |
|---|---|
| Base shells (name, slot, armor rating / base damage, damage type split, scaling profile, auto-attack speed, set family) | Which shell drops from which enemy |
| Affix blocks (name, tier, scope tags, effect type, effect payload, slot restrictions) | Which blocks are assembled onto the shell |
| Zone loot pools (which shells and blocks are available in each zone) | Quality tier roll (weighted, with pity protection) |
| Tier point budgets | Smart weighting bias (see below) |

The designer authors the available components; the engine selects combinations at drop time. Every generated combination must be prevalidated to prevent broken or invalid items.

## Smart Drop Weighting

When a drop is generated, there is a **30–50% chance** (tunable) that the engine biases the block selection toward the party's currently active skills, as reported by the [[Skills & Proficiencies]] per-action XP activity.

- **Example:** If the XP Pool reports the party is actively using Sword, Heavy Armor, and Fire Magic, the engine weights the block pool toward STR/VIT/INT stat blocks, Sword-scoped blocks, Heavy Armor-scoped blocks, and Fire Magic-scoped blocks.
- **The remaining 50–70%** of drops are rolled without bias, pulling randomly from the zone's full curated pool. This preserves surprise and invites off-spec discovery.
- **Party-wide input.** The weighting reads all active party members' skills, not just the selected character. A party with a tank, a mage, and a scout will produce a diverse spread of drops.
- **Not a guarantee.** Smart weighting tilts the odds. It does not guarantee specific blocks or items. Favor current builds without guaranteeing upgrades.
- **Tunable.** The 30–50% range is a starting point. If playtests show drops feeling too random, raise the bias. If drops feel too predictable, lower it. This lives in `TuningConfig`.

## Pity Timers (Bad Luck Protection)

Pity timers ensure the player never goes too long without seeing a meaningful upgrade. They apply to the **general expedition loot table**, not just boss kills.

### How Pity Timers Work

- The engine tracks a per-tier counter for each expedition zone. Every time an item of that tier drops, the counter resets. Every time a kill or chest does *not* drop that tier, the counter increments.
- When the counter hits the tier's threshold, the next drop from that zone is guaranteed to be at least that tier.

| Tier | Pity Threshold (kills/chests without a drop of this tier or higher) | Notes |
|---|---|---|
| T2 | 5 drops | Early-game upgrades should occur steadily. |
| T3 | 10 drops | Mid-game upgrades should remain accessible. |
| T4 | 15 drops | Long leash. T4 is gated by level/expedition count first, then pity. |
| T5 | 20 drops | T5 is endgame-only. |

- **T4 and T5 gates.** Before pity timers even apply, T4 and T5 items are gated behind a general level threshold or expedition-count threshold (e.g., "T4 items begin dropping after Expedition 5"). Exact gates are tuning candidates.
- **Pity does not override smart weighting.** If the pity timer forces a T3 drop, smart weighting still applies to the block selection within that T3 item.
- **Transparency.** The pity counter is not shown to the player directly (to avoid UI clutter), but the combat log can report "Pity timer triggered: guaranteed T3 drop" when it fires, consistent with [[Design Principles]] → Transparency Over Mystery.

## Base Shell Variants (Scaling Approach)

When the player revisits a zone at a higher level, the gear must still be relevant. Use **authored base shell variants** rather than dynamic zone-level scaling.

- Each set family has tiered base shells for different level brackets.
  - *Example:* The Iron family might have **Iron** (Level 1–10), **Cold-Iron** (Level 15–25), and **True-Iron** (Level 30–40) variants. Each variant has higher base armor rating or base damage, but the same family tag for set bonuses.
- For example, a Cold-Iron Breastplate is a distinct authored upgrade from an Iron Breastplate, rather than a hidden increase to the same shell.
- The number of variants per family and their level brackets are content-authoring decisions, not system rules. They live in the zone loot pools.
- **Item levels** (the exact numeric scaling of base shells across brackets) are parked pending [[Enemy Overview]], which will define the enemy damage/health curve that gear must keep pace with.

## Set Family Drops

Set families are an armor-only phenomenon (see [[Gear Slots & Silhouette]] → Set Bonuses via Base Families).

- Every armor base shell belongs to a set family (Iron, Shadowweave, Ruby, etc.).
- Set bonuses activate at 2, 3, and 4 pieces worn. A 5th piece of the same family adds no further set bonus.
- Set bonuses are small (worth less than one Major block swap). They support an archetype; they do not gate a build.
- Because set bonuses are tied to the family tag on the base shell, the drop engine does not need special set-drop logic. The player naturally accumulates family pieces by playing a zone that drops that family.
- **Signature sets** (hand-authored multi-item wow effects) are deferred alongside signature blocks.
