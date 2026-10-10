[[Home]] > [[Equipment & Build Synergy]] > [[Affixes & Modularity]]

# Affixes & Modularity

**Status: DRAFT — NOT LOCKED.** This page defines the affix block system, the backbone of authored‑composed loot. Items are handcrafted by snapping reusable blocks together; blocks tag abilities by category so synergies emerge across skill trees (see [[Skills & Proficiencies]] → Cross‑Category Synergies). There are no procedural RNG rolls and no drop‑rate chase. Sections marked **[PROPOSED]** await co‑designer confirmation.

## What Is Already Forced (Entailed by Locked Rules)

These are not new decisions; they follow from pages we locked, restated here so the affix system cannot silently contradict them.

- **Blocks scope by tag, not by specific ability id (by default).** A block reads "your *Fire* abilities…", never "your *Fireball*…". This is required by the Cross‑Category Synergies rule: an unlock path may differ from the ability logic, and a block that hard‑coded one ability would break that separation. Specific‑ability targeting is permitted only as a rare, top‑tier exception — see **[PROPOSED] Q3** below.
- **Gear stat bonuses live on blocks, not on item shells.** Armor pieces do not inherently carry stats ([[Armor Data Model]] → "What Armor Pieces Do NOT Carry"); weapon shells carry base damage + type split + scaling profile, not stats. The +1…+5 stat budget from the Relative Delta Rule ([[Stat Math & Derived Values]]) is delivered exclusively through stat blocks.
- **Specific elemental resistances live on blocks (or passives/statuses), never inherently.** ([[RTwP Combat Core]] → Defensive Rolls → Magic Resistance). The engine still clamps the 75% total‑element cap regardless of how a block stacks.
- **Anti‑Crit is inherently a skill benefit; it may *also* appear as a block.** ([[Armor Data Model]].)
- **Auto‑attacks never apply status effects** ([[Weapon Data Model]] → Auto‑Attack Rules). Therefore any block that grants status application must scope to *abilities*. A block that would grant status application to *auto‑attacks* is a deliberate override of a locked rule — see **[PROPOSED] Q4**.
- **Block effects are structured data, not opaque Callables.** Same rule as [[Status Effects Schema]] → "Callables and Authored Content": use effect types, registered behaviors, and explicit conditions. This keeps blocks inspectable and moddable.
- **Authoring is Inspector‑driven.** Blocks and items are `Resource` assets edited in the Godot Inspector, consistent with the artist‑first / `TuningConfig` ethos ([[Coding Principles]], [[Stat Math & Derived Values]] → Tuning Protocol). No block logic is hardcoded in gameplay scripts.

## Block Anatomy (Proposed Data Shape)

A block is a reusable `AffixBlock` Resource. Proposed Inspector field order:

- `id` (StringName): unique engine identifier.
- `display_name` (String): player‑facing label shown on the item tooltip (e.g., "Emberbrand").
- `description` (String): tooltip line, written with the block's fixed magnitude baked in (see magnitude note below).
- `icon_reference` (Resource): small UI glyph for the tooltip line (controller‑first scanning).
- `tier` (Enum: Minor / Major / Signature): power‑budget class. Drives where the block may appear and how many an item may carry.
- `scope_tags` (Array[StringName]): what the block applies to. Orthogonal axes; see Tag Taxonomy below. A block with empty scope_tags is a global/mitigation/stat block.
- `effect_type` (Enum): the category of thing it does (see Effect Library below).
- `effect_payload` (Resource): structured data interpreting `effect_type`. Never a raw Callable.
- `slot_restrictions` (Array[Enum: Any / Weapon / Off‑Hand / Head / Chest / Legs / Hands / Boots / Amulet / Ring]): which item slots may carry this block. An authored guardrail so, e.g., "+Block Chance" never rolls onto a helmet.

**Magnitude is fixed per block, not scaled per item.** A "+2 STR" block and a "+5 STR" block are two distinct authored blocks. This keeps authoring WYSIWYG in the Inspector (you see exactly what the item grants) at the cost of a larger library; we mitigate by only authoring the magnitudes we actually need. **[PROPOSED — low risk, but it is a library‑size tradeoff; say the word if you'd rather blocks carry a tier and read magnitude from a table.]**

## [PROPOSED] Tag Taxonomy

A block's `scope_tags` draw from orthogonal axes. A block lists **every scope axis it touches**; the engine matches an ability/item against all of them (AND). The "Axes Touched" column in the catalog below is *scope only* — what a block *changes* is its effect type (next section) and appears in the block text, not the axis cell. Global blocks carry no scope tag and read `— (global)`. Every example is tier-labeled so the link between *what a tag can express* and *how much power it carries* is visible at a glance. Seed lists are expandable.

### Part A — Axis Reference (the grammar contract)

The prefix a block uses tells the player *exactly* how wide its net is. This is the layer that makes the system legible enough to headline.

| Axis | Scope values (seed) | How to read the prefix |
|---|---|---|
| **skill** | every [[Skill List]] entry (sword, axe, club, dagger, polearm, whip, unarmed, staff, bow, crossbow, throwing, wand, 1h, shield, fencer, dual_wield, 2h, heavy_armor, medium_armor, light_armor, fire_magic, frost_magic, lightning_magic, light_magic, nature_magic, shadow_magic, blood_magic, dark_magic, perception, first_aid, beast_taming, stealth) | **"Your [Skill] abilities …"** — one skill line only; never touches auto-attacks, never touches other lines that share a damage type. |
| **damage type** | the [[Core Stats & Progression]] types (slash, pierce, blunt, fire, frost, lightning, holy, shadow, nature, blood, dark) | **"[Type] damage you deal …"** — global to that type, *including* auto-attacks of that type (the one axis that deliberately crosses the auto-attack boundary; it boosts auto-attack *damage*, never status — see QD). |
| **status** | ids/categories from [[Status Effects Schema]] (burn, bleed, stun, poison, marked, …) | as a *condition*: **"Against [Status] targets …"**; as an *object of apply/consume* it appears inside the sentence, not as a prefix. |
| **function** | damage, heal, buff, debuff, cc, dot, hot, shield, mobility, summon, info, threat, resource | **"Your [function] abilities …"** — by what an ability *does*, across all skill lines. |
| **resource** | stamina, mana, health | as a *filter*: **"Abilities that [resource condition] …"**; as the *thing modified* (cost/regen/pool) it appears inside the sentence. |
| **— (global)** | no scope tag | plain statement; applies to the character everywhere (flat stats, global mitigation, trigger blocks). Slot restrictions are a separate field and do not appear here. |

### Part B — Block Catalog (sorted by tier)

| Tier | Axes Touched | Example Block |
|---|---|---|
| Minor | skill | "Your Shield abilities generate +25% Threat." |
| Minor | skill | "Stamina costs of your 1-Handed abilities −10%." |
| Minor | damage type | "Slash damage you deal +5%." |
| Minor | status | "Your Burn effects last +2s." |
| Minor | function | "Your mobility abilities have 10% less cooldown." |
| Minor | — (global) | "+2 DEX." *(slot-restricted to weapons via slot_restrictions, not via scope)* |
| Minor | — (global) | "Physical damage taken −5%." |
| Major | skill | "Your Sword abilities deal +10% damage." |
| Major | skill | "Your Fire Magic abilities cost 15% less Mana." |
| Major | skill | "Your Heavy Armor abilities grant +5% physical damage reduction." *(derived % per QB)* |
| Major | skill, function | "Your Light Magic heals restore +10% amount." |
| Major | damage type | "Fire damage you deal +12%." |
| Major | status | "Against Burning targets, damage +15%." |
| Major | function | "Your heal abilities restore +10% amount." |
| Major | function | "Your mobility abilities have 15% less cooldown." |
| Major | resource | "Spells that cost Mana have their cooldown reduced 10%." |
| Major | — (global) | "+8% Magic Resist." |
| Signature | skill | "Spend Health instead of Mana for your Fire Magic abilities." |
| Signature | damage type | "Pierce damage you deal ignores 10% of the target's Armor." |
| Signature | function | "Your CC abilities +1s duration." *(CC duration is potent → top tier)* |
| Signature | — (global) | "On crit, consume all Burn stacks to deal +200% weapon damage." *(consume names its payoff — authoring rule)* |
| Signature | — (global) | "Your abilities apply Poison on hit." *(apply is an effect; scope is global)* |

### Tooltip Grammar Contract

- **"Your [Skill] abilities …"** → one skill line's abilities only.
- **"[Type] damage you deal …"** → that damage type everywhere, auto-attacks included.
- **"Your [function] abilities …"** → by what the ability does, across lines.
- **"Against [Status] targets …"** → a condition gate.
- **"On [event], consume all [Status] stacks to [payoff]."** → consume blocks always state the buy; a dangling "consume X" is invalid authoring.
- **Mitigation blocks** read in derived % by default ("Physical damage taken −5%"); the player-facing **Total Armor Rating** is surfaced transparently in a mitigation breakdown tooltip (mirroring the locked Dodge tooltip), not on the block itself.

A block may carry tags on several scope axes at once; the tooltip reads as one sentence, the engine reads it as an AND across axes. That composition is the depth: a "Fire Magic" item and a "fire damage" item behave differently *because the tags differ*, not because the engine has special cases.

## [PROPOSED] Effect Library (Seed Categories)

The `effect_type` enumeration — the taxonomy the block library is built against. Each lists 1–2 example blocks; **[V1]** marks the seed set that proves the system in the prototype.

- **stat_add** — flat Effective‑stat bonus. *[V1] Keen Edge: +2 DEX (weapon‑only, Minor).*
- **resource_mod** — cost / regen / pool changes, scoped by tag. *[later] Deep Well: Mana regen +10% (school‑scoped, Major).*
- **damage_mod** — flat or % damage, optionally conditional on a status tag. *[V1] Emberbrand: Fire abilities +12% damage (Major).*
- **mitigation_mod** — armor / resist / dodge / block / anti‑crit nudges. *[V1] Warden's Focus: +8% Magic Resist (armor+jewelry, Major).*
- **status_apply** — grants an ability the power to apply a status on hit (ability‑scoped only; see Q4). *[V1] Cinderheart: your auto‑attacks apply Burn on hit (Signature — the override test).*
- **status_interact** — bonus vs. a status, or consume/extend a status. *[later] Pyromaniac: +25% damage to Burning targets (Major).*
- **trigger** — reactive effect on a combat event (parry, crit, kill, low‑health). *[V1] Riposte Trainer: on Parry, next auto‑attack is a guaranteed crit (Signature).*
- **utility_mod** — speed, cast time, cooldown, movement, range. *[V1] Swiftfoot: +5% movement speed (boots‑only, Minor).*
- **threat_mod** — threat generation/reduction/scaling, scoped by tag. *[later] Cold Commander: threat generated −20% (Major).*
- **info_mod** — Perception/information affordances. *[later].*

## Authoring UX (Intended Workflow)

To create an item, the designer opens an `ItemResource` in the Inspector, sets its shell properties (type, slot, use‑case, base damage or armor rating, damage‑type split, scaling profile, auto‑attack speed per [[Weapon Data Model]] / [[Armor Data Model]]), then snaps 0–N blocks from a dropdown **filtered live by `slot_restrictions` and the item's Quality Tier budget**. The tooltip renders one colored line per block plus the shell stats. No code, no computation — what you snap is what the player reads. This is the same Inspector‑first discipline as `TuningConfig` and the Status Effects editor.

## Balance Guardrails

- Every block declares its tier; the per‑item quota ([[#Tier System & Per-Item Budget|above]]) is the primary balance lever.
- Caps are enforced at resolution, so no block combination can breach Band Discipline.
- Conditional blocks (damage‑vs‑status, trigger blocks) are budgeted as Major/Signature precisely because conditionality is where authored power hides; a "+12% vs Burning" is not the same as a flat "+12%".
- The Relative Delta Rule still governs magnitude: a single block should move a derived stat ~2–5pp or a pool ~5–15%. If a block's effect reads as noise or as inflation at its tier, it's mis‑tiered, not mis‑valued.

## [PROPOSED] Open Questions (Need Your Call)

1. **Q1 – Tier/quota shape.** Approve the Minor/Major/Signature + Quality‑Tier matrix, or prefer a numeric per‑item power budget?
2. **Q2 – Tag taxonomy.** Approve the axes, especially the **school vs. damage‑type** split? Trim or merge anything?
3. **Q3 – Specific‑ability blocks.** Forbidden / Signature‑only / budgeted‑allowed? *Recommendation: Signature‑only*, so "Fireball costs 0 mana" exists but is rationed and reads as a relic‑tier wow.
4. **Q4 – Auto‑attack status override.** The locked rule says auto‑attacks never apply status. Allow a Signature block to explicitly override it (a flaming sword that burns on hit), or keep the rule absolute and route all status application through abilities? *Recommendation: allow as a named Signature exception* — it's exactly the bespoke power we reserved freedom for — but this is a real rule break, so it's your call, not mine.
5. **Q5 – Item quality naming & color.** Tier names above (Starter/Standard/Refined/Notable/Relic) are placeholders. Color‑coding the item *name* by tier is near‑universal community practice and aids controller scanning; do you want it, and do you have a naming preference (neutral vs. WoW‑flavored)?
6. **Q6 – Big‑lever blocks.** Attack‑speed and cooldown‑modifier blocks are powerful (they touch the per‑weapon timer / GCD we just split). *Recommendation: allow attack‑speed only as Signature; park cooldown‑modifiers* until the prototype tells us whether GCD manipulation feels good. Confirm or redirect.
7. **V1 seed.** The five **[V1]** blocks above deliberately exercise every effect category, all three tiers, slot restrictions, tag scoping, the Q4 override, and a trigger. Approve as the prototype's affix seed, or swap any?

## Parked (Supported, Not Designed Yet)

- **Set pieces.** A `set` tag on items would let bespoke set pieces reference each other via the same tag machinery, without building a full set system now. Supports the reserved bespoke‑freedom principle.
- **Bespoke/wow items outside the block library.** Allowed by the [[Equipment & Build Synergy]] design principle; they simply won't be composed from blocks.
- **Crafting / re‑rolling blocks.** Out of scope; authored‑composed loot has no player‑side randomization. May revisit if a hub "reforge" fantasy emerges.