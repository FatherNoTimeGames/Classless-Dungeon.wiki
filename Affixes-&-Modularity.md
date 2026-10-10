[[Home]] > [[Equipment & Build Synergy]] > [[Affixes & Modularity]]

# Affixes & Modularity

**Status: STRUCTURE LOCKED.** Numeric block values, tier point costs, and set sizes are tuning candidates under the [[Stat Math & Derived Values]] → Tuning Protocol. The **signature layer** (signature blocks, signature sets, bespoke items) is locked in structure but **deferred from the V1 generator and prototype** — it remains a manual, out-of-pool wow layer for later authoring.

Items are handcrafted by snapping reusable **affix blocks** onto an item shell. Blocks tag abilities by category so synergies emerge across skill lines (see [[Skills & Proficiencies]] → Cross-Category Synergies). There are no procedural RNG rolls and no drop-rate chase; the "modularity" lives in the design blocks, not in random number generators.

## What Is Already Forced (Entailed by Locked Rules)

Not new decisions — these follow from pages already locked, restated so the affix system cannot silently contradict them.

- **Blocks scope by tag, not by specific ability id (by default).** A block reads "your *Fire Magic* abilities…", never "your *Fireball*…". Required by Cross-Category Synergies. Specific-ability targeting exists only as a hand-placed **signature** (see Confirmed Decisions, Q3).
- **Gear stat bonuses live on blocks, not on item shells.** Armor pieces do not inherently carry stats ([[Armor Data Model]]); weapon shells carry base damage + type split + scaling profile, not stats. The +1…+5 stat budget from the Relative Delta Rule ([[Stat Math & Derived Values]]) is delivered exclusively through stat blocks.
- **Specific elemental resistances live on blocks (or passives/statuses), never inherently** ([[RTwP Combat Core]] → Defensive Rolls). The engine clamps the 75% total-element cap regardless of stacking.
- **Anti-Crit is inherently a skill benefit; it may also appear as a block** ([[Armor Data Model]]).
- **Auto-attacks never apply status effects** ([[Weapon Data Model]] → Auto-Attack Rules). Any block granting status application scopes to *abilities*. A block that grants status application to *auto-attacks* is a deliberate, named **signature** override (see Confirmed Decisions, Q4).
- **Damage type is independent of school.** A fire-damage dagger and a blood-magic bolt prove it: blood direct damage is *physical*, shadow/dark bolts are *dark*, and a weapon may deal elemental damage. Blocks key on damage type where they mean to cross the auto-attack boundary (see Tag Taxonomy, Axis 2).
- **Block effects are structured data, not opaque Callables** (same rule as [[Status Effects Schema]]): effect types, registered behaviors, explicit conditions. Keeps blocks inspectable and moddable.
- **Authoring is Inspector-driven.** Blocks and items are `Resource` assets edited in the Godot Inspector, consistent with the artist-first / `TuningConfig` ethos ([[Coding Principles]]). No block logic is hardcoded in gameplay scripts.

## Block Anatomy (Data Shape)

A block is a reusable `AffixBlock` Resource. Inspector field order:

- `id` (StringName): unique engine identifier.
- `display_name` (String): player-facing label on the item tooltip (e.g., "Emberbrand").
- `description` (String): tooltip line, with the block's fixed magnitude baked in (see magnitude note below).
- `icon_reference` (Resource): small UI glyph for controller-first tooltip scanning.
- `tier` (Enum: Minor / Major / Signature): power-budget class. Drives where the block may appear and its point cost.
- `scope_tags` (Array[StringName]): what the block applies to — see Tag Taxonomy. Empty = global.
- `effect_type` (Enum): the category of thing it does — see Effect Library.
- `effect_payload` (Resource): structured data interpreting `effect_type`. Never a raw Callable.
- `slot_restrictions` (Array[Enum: Any / Weapon / Off-Hand / Head / Chest / Legs / Hands / Boots / Amulet / Ring]): which slots may carry this block. An authored guardrail (e.g., "+Block Chance" never on a helmet). Slot restriction is **not** a scope axis; it never appears in `scope_tags`.

**Magnitude is fixed per block, not scaled per item.** "+2 STR" and "+5 STR" are two distinct authored blocks. WYSIWYG in the Inspector at the cost of a larger library; mitigate by authoring only the magnitudes actually needed.

## Per-Item Power Budget

Blocks carry a point cost: **Minor = 1 pt, Major = 2 pt.** Each item's Quality Tier sets a point budget; the generator composes Minor/Major blocks within it. **Signature blocks are outside the generator** — manually authored, attachable to any tier, consuming no budget points (a T1 item may carry a hand-placed signature). The engine hard-clamps every cap at resolution regardless of composition (Band Discipline).

| Tier | Points | Generator-legal compositions |
|---|---|---|
| T1 – Starter | 1 | 1 Minor |
| T2 – Standard | 2 | 1 Major · 2 Minor |
| T3 – Refined | 3 | 1 Major + 1 Minor · 3 Minor |
| T4 – Notable | 4 | 2 Major · 1 Major + 2 Minor · 4 Minor |
| T5 – Relic | 5 | 2 Major + 1 Minor · 1 Major + 3 Minor · 5 Minor |

T5's generator ceiling is 2 Major + 1 Minor; anything beyond is a manual signature.

## Tag Taxonomy

A block's `scope_tags` draw from orthogonal axes. A block lists **every scope axis it touches**; the engine matches against all of them (AND). The "Axes Touched" column below is *scope only* — what a block *changes* is its effect type (see Effect Library) and appears in the block text, not the axis cell. Global blocks carry no scope tag and read `— (global)`.

### Part A — Axis Reference (the grammar contract)

| Axis | Scope values (seed) | How to read the prefix |
|---|---|---|
| **skill** | every [[Skill List]] entry (sword, axe, club, dagger, polearm, whip, unarmed, staff, bow, crossbow, throwing, wand, 1h, shield, fencer, dual_wield, 2h, heavy_armor, medium_armor, light_armor, fire_magic, frost_magic, lightning_magic, light_magic, nature_magic, shadow_magic, blood_magic, dark_magic, perception, first_aid, beast_taming, stealth) | **"Your [Skill] abilities …"** — one skill line only; never touches auto-attacks, never touches other lines sharing a damage type. |
| **damage type** | slash, pierce, blunt, fire, frost, lightning, holy, nature, dark | **"[Type] damage you deal …"** — global to that type, *including* auto-attacks of that type (the one axis that deliberately crosses the auto-attack boundary; it boosts auto-attack *damage*, never status). |
| **status** | ids/categories from [[Status Effects Schema]] (burn, bleed, stun, poison, marked, …) | as a *condition*: **"Against [Status] targets …"**; as the *object* of apply/consume it appears inside the sentence, not as a prefix. |
| **function** | damage, heal, buff, debuff, cc, dot, hot, shield, mobility, summon, info, threat, resource | **"Your [function] abilities …"** — by what an ability *does*, across all skill lines. |
| **resource** | stamina, mana, health | as a *filter*: **"Abilities that [resource condition] …"**; as the *thing modified* (cost/regen/pool) it appears inside the sentence. |
| **— (global)** | no scope tag | plain statement; applies everywhere (flat stats, global mitigation, trigger blocks). |

### Part B — Block Catalog (sorted by tier)

| Tier | Axes Touched | Example Block |
|---|---|---|
| Minor | skill | "Your Shield abilities generate +25% Threat." |
| Minor | skill | "Stamina costs of your 1-Handed abilities −10%." |
| Minor | damage type | "Slash damage you deal +5%." |
| Minor | status | "Your Burn effects last +2s." |
| Minor | function | "Your mobility abilities have 10% less cooldown." |
| Minor | — (global) | "+2 DEX." *(slot-restricted to weapons via slot_restrictions)* |
| Minor | — (global) | "Physical damage taken −5%." |
| Major | skill | "Your Sword abilities deal +10% damage." |
| Major | skill | "Your Fire Magic abilities cost 15% less Mana." |
| Major | skill | "Your Heavy Armor abilities grant +5% physical damage reduction." *(derived %)* |
| Major | skill, function | "Your Light Magic heals restore +10% amount." |
| Major | damage type | "Fire damage you deal +12%." |
| Major | status | "Against Burning targets, damage +15%." |
| Major | function | "Your heal abilities restore +10% amount." |
| Major | resource | "Spells that cost Mana have their cooldown reduced 10%." |
| Major | — (global) | "Magic damage taken −8%." |
| Signature | skill | "Spend Health instead of Mana for your Fire Magic abilities." |
| Signature | damage type | "Pierce damage you deal ignores 10% of the target's Armor." |
| Signature | function | "Your CC abilities +1s duration." |
| Signature | — (global) | "On crit, consume all Burn stacks to deal +200% weapon damage." *(consume names its payoff)* |
| Signature | — (global) | "Your abilities apply Poison on hit." |

### Tooltip Grammar Contract

- **"Your [Skill] abilities …"** → one skill line's abilities only.
- **"[Type] damage you deal …"** → that damage type everywhere, auto-attacks included.
- **"Your [function] abilities …"** → by what the ability does, across lines.
- **"Against [Status] targets …"** → a condition gate.
- **"On [event], consume all [Status] stacks to [payoff]."** → consume blocks always state the buy; a dangling "consume X" is invalid authoring.
- **Mitigation blocks** read in derived % by default ("Physical damage taken −5%"). The raw input (Total Armor Rating) is *not* on the block.
- **Derived-stat transparency (hover rule):** the Character Sheet shows each mitigation/avoidance stat as its raw input (Total Armor Rating, Dodge %, Magic Resist %, Crit %, Block %). Hover/inspect (mouse) or the Details button (controller, per Controller-First) opens a breakdown tooltip showing formula output, any block-added flat %, the running total, and the cap — mirroring the Dodge tooltip on [[Stat Math & Derived Values]]. Players see the aggregate input *and* the derived output on demand; blocks stay in player currency.

A block may carry tags on several scope axes at once; the tooltip reads as one sentence, the engine reads it as an AND across axes. A "Fire Magic" item and a "fire damage" item behave differently *because the tags differ*, not because the engine has special cases.

## Effect Library (Seed)

The `effect_type` enumeration the block library is built against. **[V1]** marks blocks in the prototype seed.

- **stat_add** — flat Effective-stat bonus. *[V1] Keen Edge.*
- **resource_mod** — cost / regen / pool changes, optionally scoped. *Deep Well (later).*
- **damage_mod** — flat or % damage, optionally conditional on a status tag. *[V1] Emberbrand.*
- **mitigation_mod** — armor / resist / dodge / block / anti-crit nudges, in derived %. *[V1] Warden's Focus.*
- **status_apply** — grants an *ability* the power to apply a status on hit (auto-attack application is a named signature override). *Cinderheart (signature, deferred).*
- **status_interact** — bonus vs. a status, or consume/extend a status (consume must name its payoff). *Pyromaniac (later).*
- **trigger** — reactive effect on a combat event (parry, crit, kill, low-health). *Riposte Trainer (signature, deferred).*
- **utility_mod** — movement speed, cast time, specific-ability cooldown, range. *Swiftfoot (later).*
- **threat_mod** — threat generation/reduction/scaling, scoped by tag. *Cold Commander (later).*
- **info_mod** — Perception/information affordances. *(later).*

## Set Bonuses via Base Families

Every item is authored from a **base** — a thematic family (Iron, Steel, Shadowweave, Ruby, …) that supplies the item's shell (slot, armor rating / base damage range, scaling profile, auto-attack speed) and a **set family tag**. The base *is* the inherent shell already defined in [[Armor Data Model]]; sets add only the family tag and its bonus. This is not new architecture — it is a field on the shell we already locked.

- **Armor-only.** Sets apply to the 5 armor slots. **Weapons carry no set family tag** (a 2H "weapon set" is incoherent; this contains the mono/hybrid interaction to armor, where coverage-weighting XP-share compounding already lives). **Jewelry carries no set bonus** (it draws from the affix pool normally; see [[Gear Slots & Silhouette]]).
- **Bonus scales with pieces worn: 2 / 3 / 4.** Authored once per family, reused across every piece of that family. Width = (families × 3 bonus tiers), not (items). A 5th piece of the family adds **no** further set bonus — so wearing 4 family + 1 off-type (for a better block) costs nothing set-wise. This deliberately rewards mixing.
- **Small by rule (hard guardrail).** Because every family carries a bonus, each is minor: **a full set bonus is worth less than one Major block swap** (≈ +6–8% of something minor). Sets are a flavor/efficiency topping that supports an archetype, never a build gate. A hybrid who trades a set piece for a better block must never lose net power. If playtest shows hybrids feeling punished, resize sets — do not cut slots.
- **Signature sets = manual, out-of-pool**, parallel to signature blocks: hand-authored, rare, wow-grade multi-item effects. Normal sets are family bonuses (auto, small); signature sets are bespoke. Deferred from V1 alongside signature blocks.
- **Grammar reuse.** A family set bonus is a *collection-scope tag* — the same AND-matching grammar blocks use, applied at the item-set level.

**Honest flags:** (1) families reintroduce a mild collection vector, softened because families are common and bonuses are toppings — watch for chase-feel in playtest. (2) full armor sets compound set bonus + max Armor XP share; intended for the tank fantasy, guarded by the small-sizing rule so hybrids aren't punished.

## V1 Prototype Seed

Generator blocks only. The signature layer (Cinderheart, Riposte Trainer, signature sets) is **deferred entirely from V1** and will be reintroduced manually in a later pass.

| Block | Tier | Source | Axes | Effect | Text |
|---|---|---|---|---|---|
| **Keen Edge** | Minor | generator | — (global) | stat_add | "+2 DEX." *(slot-restricted to weapons)* |
| **Emberbrand** | Major | generator | skill (fire_magic) | damage_mod | "Your Fire Magic abilities deal +12% damage." |
| **Warden's Focus** | Major | generator | — (global) | mitigation_mod | "Magic damage taken −8%." *(armor + jewelry slots; derived %)* |

These three exercise stat_add, damage_mod, mitigation_mod, both generator tiers, slot restriction, skill scoping, and the derived-% mitigation currency.

## Bespoke & Signature Layer

**Bespoke items** (hand-authored single items outside block composition) and **signature sets** (hand-authored set effects outside family bonuses) are the same philosophy at two granularities: *manually authored, out-of-generator, reserved wow-layer.* The generator produces composed items + family sets; the manual layer produces signatures + bespoke + signature sets. Currently deferred from V1; structure locked for later.

## Balance Guardrails

- Every block declares its tier; the point budget is the primary balance lever.
- Caps enforced at resolution, so no combination breaches Band Discipline.
- Conditional blocks (damage-vs-status, trigger) are budgeted Major/Signature because conditionality is where authored power hides.
- Relative Delta Rule governs magnitude: a single block should move a derived stat ~2–5pp or a pool ~5–15%. Mis-reads are mis-tiering, not mis-valuing.

## Parked

- **Crafting / reforge.** Out of scope; authored-composed loot has no player-side randomization. A hub "compose/reforge" fantasy may emerge as a **V3 prototype** focus.
- **Ability tagging (forward-compat).** The same tag vocabulary will be applied to [[Ability List]] entries after this page is signed off — every ability already owns one skill-line tag, so the hook is pre-existing; no new engine.

## Confirmed Decisions (this pillar)

- **Q1 — budget:** numeric point budget (Minor 1 / Major 2), T1–T5; signature out of generator. ✔
- **Q2 — tags:** merged single `skill` axis; school ≠ damage type ≠ function; multi-axis AND composition. ✔
- **Q3 — specific-ability blocks:** Signature-only (manual, rationed carve-out from the tag-scoping rule). ✔
- **Q4 — auto-attack status override:** allowed as a named Signature exception, manually placed. ✔
- **Q5 — quality naming/color:** Starter / Standard / Refined / Notable / Relic, color-coded item names. ✔
- **Q6 — big-lever blocks:** attack-speed = Signature-only; cooldown mods target specific ability cooldowns; **nothing modifies the GCD**. ✔
- **Q7 — V1 seed:** 3 generator blocks; signature layer deferred. ✔
- **Damage types:** Blood = physical (bleed ignores armor); Shadow + Dark unified as `dark`. ✔
- **Sets:** armor-only, 2/3/4 pieces, no jewelry, weapons excluded, small-sizing guardrail, signature sets manual. ✔