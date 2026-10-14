[[Home]] > [[Equipment & Build Synergy]] > [[Affixes & Modularity]]

# Affixes & Modularity

**Status: STRUCTURE LOCKED.** Numeric block values, tier point costs, set sizes, and example effects are tuning candidates under the [[Stat Math & Derived Values]] → Tuning Protocol. The **signature layer** — signature blocks, signature sets, and bespoke items — is locked in structure but **deferred from the V1 generator and prototype**. It remains a manual, out-of-pool wow layer for later authoring.

Items are handcrafted by snapping reusable **affix blocks** onto an item shell. Blocks tag abilities and damage sources by category so synergies emerge across skill lines (see [[Skills & Proficiencies]] → Cross-Category Synergies). There are no procedural RNG rolls and no drop-rate chase; the “modularity” lives in the design blocks, not in random number generators.

## Tooltip Bubbles and Engine Tags

The tag system is engine plumbing. Players should not need to learn database names.

- The engine may use tags such as `physical`, `magical`, `bleed`, `burn`, `dot`, `sword`, or `fire_magic`.
- Player-facing tooltips use natural language.
- When a word in a tooltip corresponds to an engine tag, the UI highlights that word with a bubble or similar visual marker, similar to how Last Epoch marks interacting terms.
- In this page, square brackets around a word, such as `[Burn]` or `[physical]`, mean “this word would receive the tooltip bubble/highlight in-game.” The brackets are documentation shorthand only.
- Tooltips should not display raw tag syntax, should not show literal brackets, and should not use the word “tag” unless the UI is explicitly in a glossary/tutorial context.

Examples of intended tooltip wording:

- “Consumes `[Bleed]` stacks to deal bonus damage.”
- “Your `[Burn]` effects last longer.”
- “All `[physical]` damage you deal converts to `[magic]` damage.”
- “Your `[Sword]` abilities deal +10% damage.”
- “`[Magic]` damage you deal ignores 10% of the target’s Magic Resistance.”

The player reads normal game language. The engine resolves the underlying tag matching.

## What Is Already Forced

These rules are entailed by already-locked systems. They are restated here so the affix system cannot silently contradict the rest of the wiki.

- **Blocks scope by tag/category by default.** A block normally reads “your `[Fire Magic]` abilities…”, not “your Fireball…”. Specific-ability targeting exists only as a hand-placed **signature** effect.
- **Borrowed abilities retain their authored skill-scope identity.** A block boosting Axe abilities still affects an Axe ability performed with a Sword when that ability is legally cross-compatible. Its qualifying weapon XP goes to the equipped Sword configuration, not Axe. Equipment requirements, discovery metadata, affix scope, and XP routing are separate roles; see [[Abilities & Spells]].
- **Tags are engine-facing, not tooltip-facing.** Tooltips use natural language with bubble-highlighted terms where appropriate.
- **Gear stat bonuses live on blocks, not on item shells.** Armor pieces do not inherently carry stats (see [[Armor Data Model]]). Weapon shells carry base damage, damage type split, scaling profile, and auto-attack speed, not stat bonuses. The +1…+5 stat budget from the Relative Delta Rule (see [[Stat Math & Derived Values]]) is delivered through stat blocks.
- **Specific elemental resistances live on blocks, passives, or statuses, never inherently on armor shells** (see [[RTwP Combat Core]] → Defensive Rolls). The engine clamps each element’s total resistance at 75% regardless of stacking.
- **Anti-Crit is inherently an Armor Skill benefit.** It may also appear as a block, but it is not an inherent armor-shell property.
- **Auto-attacks never apply status effects** (see [[Weapon Data Model]] → Auto-Attack Rules). Any block granting status application scopes to abilities unless it is a named signature override.
- **Damage classification is separate from damage type.**
  - Physical damage includes Slash, Pierce, and Blunt, and is normally mitigated by Armor.
  - Magical damage includes Fire, Frost, Lightning, Holy, Nature, Dark, and generic magic, and is normally mitigated by Magic Resistance.
  - Magic damage does not interact with Armor unless an effect explicitly changes the damage classification or authors a rare exception.
  - A damage source may have both physical and magical pockets through Split Calculation or authored hybrid damage.
  - Generic magic damage with no specific element is mitigated by blanket Magic Resistance only.
  - Elemental magic damage is mitigated by blanket Magic Resistance plus any specific resistance to that element, subject to the 75% total-element cap.
- **Luck is not currently a damage classification.** LCK affects Critical Strike Chance. A weapon or ability that scales with LCK still deals its authored physical or magical damage unless a future design explicitly changes that.
- **Block effects are structured data, not opaque Callables.** This follows the same rule as [[Status Effects Schema]]: use enumerated types, registered behaviors, explicit conditions, and structured payloads.
- **Authoring is Inspector-driven.** Blocks and items are `Resource` assets edited in the Godot Inspector, consistent with the artist-first / `TuningConfig` ethos (see [[Coding Principles]] and [[Stat Math & Derived Values]] → Tuning Protocol). No block logic is hardcoded in gameplay scripts.

## Block Anatomy

A block is a reusable `AffixBlock` Resource. Proposed Inspector field order:

- `id` (StringName): Unique engine identifier.
- `display_name` (String): Player-facing block name shown on the item tooltip, for example “Emberbrand.”
- `description` (String): Player-facing tooltip text. This uses natural language. Bracket notation in wiki examples is only documentation shorthand for UI bubbles.
- `tooltip_terms` (Array[TooltipTerm Resource], optional): Maps visible words or phrases to engine tags.  
  Example:
  - displayed term: “Bleed” → engine tag: `bleed`
  - displayed term: “Burn” → engine tag: `burn`
  - displayed term: “physical damage” → engine classification: `physical`
  - displayed term: “magic damage” → engine classification: `magical`
  - displayed term: “Sword abilities” → engine skill tag: `sword`

  The UI uses this mapping to decide which words receive the tooltip bubble/highlight. The player does not see raw tag names.
- `icon_reference` (Resource): Small UI glyph for controller-first tooltip scanning.
- `tier` (Enum: Minor / Major / Signature): Power-budget class.
- `scope_tags` (Array[StringName]): What the block applies to. Empty means global.
- `effect_type` (Enum): The category of thing it does. See Effect Library.
- `effect_payload` (Resource): Structured data interpreting `effect_type`. Never a raw Callable.
- `slot_restrictions` (Array[Enum: Any / Weapon / Off-Hand / Head / Chest / Legs / Hands / Boots / Amulet / Ring]): Which item slots may carry this block. This is an authored guardrail and is not a scope axis.

**Magnitude is fixed per block, not scaled per item.** “+2 DEX” and “+5 DEX” are two distinct authored blocks. This keeps authoring WYSIWYG in the Inspector at the cost of a larger library. Mitigate by authoring only the magnitudes actually needed.

## Per-Item Power Budget

Blocks carry a point cost:

- **Minor = 1 pt**
- **Major = 2 pt**
- **Signature = outside the generator pool**

Each item’s Quality Tier sets a point budget. The generator composes Minor/Major blocks within that budget. Signature blocks are manually authored, attachable to any tier, and consume no budget points. A T1 item may carry a hand-placed signature if intentionally authored.

| Tier | Points | Generator-legal compositions |
|---|---:|---|
| T1 – Starter | 1 | 1 Minor |
| T2 – Standard | 2 | 1 Major · 2 Minor |
| T3 – Refined | 3 | 1 Major + 1 Minor · 3 Minor |
| T4 – Notable | 4 | 2 Major · 1 Major + 2 Minor · 4 Minor |
| T5 – Relic | 5 | 2 Major + 1 Minor · 1 Major + 3 Minor · 5 Minor |

T5’s generator ceiling is 2 Major + 1 Minor. Anything beyond that is a manual signature.

The engine still hard-clamps every cap at resolution regardless of composition. Band Discipline is enforced by the combat engine, not trusted to the authoring tool.

## Tag Taxonomy

A block’s `scope_tags` draw from orthogonal axes. A block lists every scope axis it touches. The engine matches an ability, weapon, spell, or periodic effect against all of them using AND logic.

The “Axes Touched” column below is scope only. What a block changes is its effect type, described in the block text and handled by the Effect Library.

### Part A — Axis Reference

| Axis | Scope values | How to read the tooltip wording |
|---|---|---|
| **skill** | every [[Skill List]] entry: sword, axe, club, dagger, polearm, whip, unarmed, staff, bow, crossbow, throwing, wand, 1h, shield, fencer, dual_wield, 2h, heavy_armor, medium_armor, light_armor, fire_magic, frost_magic, lightning_magic, light_magic, nature_magic, shadow_magic, blood_magic, dark_magic, perception, first_aid, beast_taming, stealth | “Your `[Sword]` abilities…” / “Your `[Fire Magic]` abilities…” / “Your `[Heavy Armor]` abilities…” — scoped to one skill line only. Does not touch auto-attacks unless the block explicitly includes them. |
| **damage classification** | physical, magical | “`[Physical]` damage you deal…” / “`[Magic]` damage you deal…” — broad category covering all sources of that classification, including auto-attacks and periodic damage unless explicitly excluded. Conversion effects may change a source’s classification. |
| **damage type** | slash, pierce, blunt, fire, frost, lightning, holy, nature, dark | “`[Slash]` damage you deal…” / “`[Fire]` damage you deal…” — specific damage type. Includes auto-attacks of that type. This axis deliberately crosses the auto-attack boundary for damage bonuses, but never grants status application to auto-attacks unless a signature override exists. |
| **status** | ids/categories from [[Status Effects Schema]], for example burn, bleed, poison, stun, marked | As a condition: “Against targets with `[Burn]`…” As an object of apply/consume: “Consumes `[Bleed]` stacks…” / “Your abilities apply `[Poison]` on hit.” Tooltips use natural status names, not raw ids. |
| **function** | damage, heal, buff, debuff, cc, dot, hot, shield, mobility, summon, info, threat, resource | “Your heal abilities…” / “Your mobility abilities…” — scoped by what an ability does, across skill lines. |
| **resource** | stamina, mana, health | “Spells that cost Mana…” / “Abilities that spend Health…” — used as a filter or as the resource being modified. |
| **— global** | no scope tag | Plain statement applying to the character everywhere, such as flat stats, global mitigation, or trigger blocks. Slot restrictions are separate and do not appear here. |

### Part B — Block Catalog

Examples are sorted by tier. Bracketed words indicate tooltip bubble/highlight targets, not literal text.

| Tier | Axes Touched | Example Block |
|---|---|---|
| Minor | skill | “Your `[Shield]` abilities generate +25% Threat.” |
| Minor | skill | “Stamina costs of your `[1-Handed]` abilities −10%.” |
| Minor | damage type | “`[Slash]` damage you deal +5%.” |
| Minor | damage classification | “`[Physical]` damage you deal +5%.” |
| Minor | status | “Your `[Burn]` effects last +2s.” |
| Minor | function | “Your mobility abilities have 10% less cooldown.” |
| Minor | — global | “+2 DEX.” |
| Minor | — global | “`[Physical]` damage taken −5%.” |
| Major | skill | “Your `[Sword]` abilities deal +10% damage.” |
| Major | skill | “Your `[Fire Magic]` abilities cost 15% less Mana.” |
| Major | skill | “Your `[Heavy Armor]` abilities grant +5% physical damage reduction.” |
| Major | skill, function | “Your `[Light Magic]` heals restore +10% amount.” |
| Major | damage type | “`[Fire]` damage you deal +12%.” |
| Major | damage classification | “`[Magic]` damage you deal +10%.” |
| Major | status | “Against targets with `[Burn]`, damage +15%.” |
| Major | function | “Your heal abilities restore +10% amount.” |
| Major | resource | “Spells that cost Mana have their cooldown reduced 10%.” |
| Major | — global | “Magic damage taken −8%.” |
| Signature | skill | “Spend Health instead of Mana for your `[Fire Magic]` abilities.” |
| Signature | damage type | “`[Pierce]` damage you deal ignores 10% of the target’s Armor.” |
| Signature | damage classification | “`[Magic]` damage you deal ignores 10% of the target’s Magic Resistance.” |
| Signature | function | “Your CC abilities +1s duration.” |
| Signature | — global | “On crit, consume all `[Burn]` stacks to deal +200% weapon damage.” |
| Signature | — global | “Your abilities apply `[Poison]` on hit.” |
| Signature | damage classification | “All `[physical]` damage you deal converts to `[magic]` damage.” *(Deferred conceptual example. Not V1 generator content. Requires explicit balancing rules before implementation.)* |

## Tooltip Grammar Contract

- “Your `[Skill]` abilities…” → one skill line’s abilities only.
- “`[Type]` damage you deal…” → that specific damage type everywhere, auto-attacks included.
- “`[Physical]` damage you deal…” / “`[Magic]` damage you deal…” → that broad damage classification everywhere, auto-attacks and periodic damage included unless the block explicitly excludes them.
- “Your heal abilities…” / “Your mobility abilities…” → scoped by ability function.
- “Against targets with `[Status]`…” → condition gate.
- “Consumes `[Status]` stacks to [payoff].” → consume effects always state the payoff. A dangling “consume X” is invalid authoring.
- Mitigation blocks read in derived % by default, for example “`[Physical]` damage taken −5%.” The raw input, such as Total Armor Rating, is not placed on the block.
- Derived-stat transparency follows the hover rule in [[Stat Math & Derived Values]]: the Character Sheet shows raw inputs such as Total Armor Rating, Dodge %, Magic Resist %, Crit %, Block %, and Block Mitigation. Hover/inspect or controller Details opens the breakdown, formula output, block-added flat %, running total, and cap.
- Tags are invisible plumbing. Tooltips should not expose raw tag names such as `physical`, `magical`, `bleed`, or `dot`. They should use natural player language: “`[physical]` damage,” “`[Bleed]` stacks,” “`[Burn]` effects,” etc. The engine maps those displayed terms to tags internally.

A block may carry tags on several scope axes at once. The tooltip reads as one sentence. The engine reads it as an AND across axes. That composition is the depth: a `[Fire Magic]` item and a `[fire]` damage item behave differently because the tags differ, not because the engine has special cases.

## Effect Library

The `effect_type` enumeration is the taxonomy the block library is built against. `[V1]` marks blocks in the prototype seed.

- **stat_add** — flat Effective-stat bonus.  
  *[V1] Keen Edge.*

- **resource_mod** — cost, regeneration, or pool changes, optionally scoped.  
  *Deep Well — later.*

- **damage_mod** — flat or percentage damage change, optionally conditional on a status tag or damage classification.  
  *[V1] Emberbrand.*

- **mitigation_mod** — armor, resistance, dodge, block, or anti-crit nudges, expressed in player-facing derived % where appropriate.  
  *[V1] Warden’s Focus.*

- **status_apply** — grants an ability the power to apply a status on hit. Auto-attack application is a named signature override only.  
  *Cinderheart — signature, deferred.*

- **status_interact** — extends, modifies, consumes, or reacts to an existing status. Consume effects must name their payoff.  
  *Pyromaniac — later.*

- **trigger** — reactive effect on a combat event such as parry, crit, kill, or low health.  
  *Riposte Trainer — signature, deferred.*

- **utility_mod** — movement speed, cast time, specific ability cooldown, or range. Cooldown modifiers target specific ability cooldowns, not the GCD.  
  *Swiftfoot — later.*

- **threat_mod** — threat generation, reduction, or scaling, scoped by tag.  
  *Cold Commander — later.*

- **info_mod** — Perception/information affordances.  
  *Later.*

- **damage_convert** — changes a damage source’s classification or element.  
  *Deferred conceptual effect. Not V1 generator content. If implemented later, it must explicitly define scope, resulting classification, resulting element if any, scaling behavior, mitigation behavior, and any balancing reduction.*

## Set Bonuses via Base Families

Every item is authored from a base — a thematic family such as Iron, Steel, Shadowweave, or Ruby. The base supplies the item’s shell: slot, armor rating or base damage range, scaling profile, auto-attack speed, and a set family tag. The base is the inherent shell already defined in [[Armor Data Model]]. Sets add only the family tag and its bonus.

- **Armor-only.** Sets apply to the 5 armor slots. Weapons carry no set family tag. Jewelry carries no set bonus.
- **Bonus scales with pieces worn: 2 / 3 / 4.** Bonuses are authored once per family and reused across every piece of that family. A 5th piece of the same family adds no further set bonus, so swapping one piece for a better affix block does not silently lose extra set value.
- **Small by rule.** Because every family carries a bonus, each bonus is deliberately minor. A full set bonus must be worth less than one Major block swap. Sets support an archetype; they do not gate a build.
- **Signature sets are manual and out-of-pool.** Normal sets are family bonuses. Signature sets are bespoke, hand-authored, rare, multi-item effects. Signature sets are deferred from V1 alongside signature blocks.
- **Grammar reuse.** A family set bonus is conceptually a collection-scope tag. It uses the same matching grammar as blocks, applied at the item-set level instead of the ability level.

Honest flags:

- Families reintroduce a mild collection vector. This is acceptable because families are common and bonuses are toppings, not meals. Watch for chase-feel in playtest.
- Full armor sets compound set bonus plus maximum Armor Skill XP share. This is intended for the tank fantasy, but the small-sizing guardrail exists so hybrids are not punished for mixing armor types.

## V1 Prototype Seed

The V1 prototype uses generator blocks only. The signature layer is deferred entirely from V1.

| Block | Tier | Source | Axes | Effect | Text |
|---|---|---|---|---|---|
| **Keen Edge** | Minor | generator | — global | stat_add | “+2 DEX.” Slot-restricted to weapons. |
| **Emberbrand** | Major | generator | skill: fire_magic | damage_mod | “Your `[Fire Magic]` abilities deal +12% damage.” |
| **Warden’s Focus** | Major | generator | — global | mitigation_mod | “Magic damage taken −8%.” Slot-restricted to armor and jewelry. |

These three exercise:

- stat_add
- damage_mod
- mitigation_mod
- Minor and Major tiers
- slot restrictions
- skill scoping
- global scoping
- derived-% mitigation language

V1 does **not** include:

- signature blocks
- signature sets
- damage conversion
- auto-attack status overrides
- attack-speed blocks
- GCD modifiers

## Bespoke and Signature Layer

Bespoke items and signature sets are the same philosophy at different granularities:

- **Bespoke item:** a hand-authored single item that may fall outside normal block composition.
- **Signature block:** a hand-authored single block outside the generator pool.
- **Signature set:** a hand-authored multi-item set effect outside normal family set bonuses.

The generator produces composed items and family sets. The manual layer produces signatures, bespoke items, and signature sets.

This layer is locked in structure but deferred in practice. It is the reserved wow-layer for later development.

## Balance Guardrails

- Every block declares its tier. The point budget is the primary balance lever.
- Caps are enforced at resolution, so no block combination can breach Band Discipline.
- Conditional blocks are budgeted as Major or Signature because conditionality is where authored power hides.
- The Relative Delta Rule still governs magnitude. A single block should move a derived stat by roughly 2–5 percentage points or a pool by roughly 5–15%. If a block reads as noise or inflation for its tier, it is mis-tiered, not merely mis-valued.
- Broad damage conversion is not V1 generator content. If implemented later, it should probably be Signature-only and must include explicit balancing constraints, such as restricted scaling, reduced total damage, authored element behavior, or clear mitigation rules.
- Cooldown modifiers target specific ability cooldowns. Nothing modifies the GCD.
- Attack-speed modifiers are Signature-only.
- Auto-attack status application is Signature-only and manually authored.
- Specific-ability blocks are Signature-only and manually authored.

## Parked

- **Damage conversion details.** Physical-to-magic, magic-to-elemental, and related conversion effects are conceptual only. They are deferred until the ability/equipment balance pass.
- **Club and Staff damage splits.** Whether Club defaults to Blunt/Magic, whether Staff defaults to Blunt/Magic, and how those splits interact with STR/WIS/INT scaling belong in [[Weapon Data Model]], not this page.
- **LCK damage identity.** LCK is currently treated as a Critical Strike modifier, not a damage classification. True damage is not planned for V1.
- **DPS meter.** Deferred. However, the engine must preserve damage attribution, source, classification, periodic vs. direct origin, and threat linkage so a future meter or breakdown tool does not require rebuilding the combat core.
- **Crafting / reforge.** Deferred. Likely a V3 prototype focus if a hub-side compose/reforge fantasy emerges.
- **Ability tagging pass.** After this page is settled, the same tag vocabulary can be applied to [[Ability List]] entries so abilities, affix blocks, and future gear effects speak the same language.

## Confirmed Decisions

- **Budget:** numeric point budget. Minor = 1 pt, Major = 2 pt. Signature is outside the generator pool.
- **Tags:** merged single `skill` axis. School, weapon, support, and armor all scope the same way.
- **Multi-axis composition:** a block may touch several scope axes. The engine ANDs them.
- **Specific-ability blocks:** Signature-only.
- **Auto-attack status override:** allowed only as a named Signature exception, manually placed.
- **Quality names:** Starter, Standard, Refined, Notable, Relic.
- **Attack speed:** Signature-only.
- **Cooldown modifiers:** specific ability cooldowns only. No GCD modifiers.
- **V1 seed:** three generator blocks only. Signature layer deferred.
- **Damage classification:** physical and magical are broad engine categories. Magic damage does not interact with Armor. Generic magic uses blanket Magic Resistance. Elemental magic can also be reduced by specific elemental resistance, subject to the 75% total-element cap.
- **Tooltip bubbles:** engine tags map to highlighted natural-language terms in tooltips. The word “tag” is not shown in normal tooltips.
- **Sets:** armor-only, 2/3/4 pieces, no jewelry set bonus, weapons excluded, small-sizing guardrail, signature sets manual and deferred.