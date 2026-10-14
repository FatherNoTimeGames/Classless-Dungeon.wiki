[[Home]] > [[Ability Tags & Authoring]]

# Ability Tags & Authoring

This page owns tag roles, category matching, tooltip vocabulary, and the separation of discovery, legality, affix matching, and XP routing. Exact implementation field names remain open.

## Unlock Skill, Equipment Legality, and XP Routing

These are separate authored properties. An ability's discovery skill determines how it becomes available; equipment requirements determine whether the character may perform it; XP routing determines what that action trains.

**Confirmed weapon XP rule:** When a qualifying weapon ability is cross-compatible, it trains the equipped weapon skills rather than its discovery skill. An ability learned through Axe but performed with a Sword trains the Sword configuration. The current provisional [[Skills & Proficiencies]] Hand Share XP baseline determines weapon/support allocation.

**Agreed authoring approach:** Use tags with explicit roles, exposed through labeled Godot Inspector fields and dropdowns. Tags can be generated or selected through those fields; routine authoring should not require memorizing tag syntax. Numeric requirements such as a skill-level threshold also have an explicit value field.

| Authored property | Example | Purpose |
| --- | --- | --- |
| Unlock skill and threshold | Axe, level threshold | How the ability is discovered. |
| Equipment requirements | Melee weapon | Which equipment can legally perform it. |
| XP category / routing | Weapon / equipped hands | Which skills the qualifying action trains. |
| Effect categories | Physical, Slash, Damage | Mitigation, effect queries, and matching. |
| Ability skill-scope identity | Axe | Which skill-scoped ability affixes match. |

**Agreed borrowed-ability affix rule:** An item that boosts Axe abilities affects an Axe ability performed with a Sword. The ability retains its authored Axe identity for that affix match, while the weapon action trains the equipped Sword configuration. Merely wielding a Sword does not rewrite the ability's skill-scope tags. Discovery, legality, affix matching, and XP routing must remain independently interpretable.

Exact Resource-field names, the tag registry, requirement-combination syntax, and validation messages remain implementation work. Do not use one origin-skill tag to silently impose a weapon restriction or redirect XP. Magic and utility XP routing remain separate design work.

## Tooltip Bubbles and Engine Tags

Tags are internal metadata. Player-facing text uses natural language.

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

The engine matches tags; the UI displays their natural-language terms.

## Tag Taxonomy

A block’s `scope_tags` draw from orthogonal axes. A block lists every scope axis it touches. The engine matches an ability, weapon, spell, or periodic effect against all of them using AND logic.

The “Axes Touched” column below is scope only. What a block changes is its effect type, described in the block text and handled by the Effect Library.

### Part A — Axis Reference

| Axis | Scope values | How to read the tooltip wording |
|---|---|---|
| **skill** | character-skill entries in [[Skill List]]: sword, axe, club, dagger, polearm, whip, unarmed, staff, bow, crossbow, throwing, wand, 1h, shield, fencer, dual_wield, 2h, heavy_armor, medium_armor, light_armor, fire_magic, frost_magic, lightning_magic, light_magic, nature_magic, shadow_magic, blood_magic, dark_magic, perception, first_aid, beast_taming, stealth | “Your `[Sword]` abilities…” / “Your `[Fire Magic]` abilities…” / “Your `[Heavy Armor]` abilities…” — scoped to one skill line only. Does not touch auto-attacks unless the block explicitly includes them. |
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
- Derived-stat transparency follows the hover rule in [[Derived Stats]]: the Character Sheet shows raw inputs such as Total Armor Rating, Dodge %, Magic Resist %, Crit %, Block %, and Block Mitigation. Hover/inspect or controller Details opens the breakdown, formula output, block-added flat %, running total, and cap.
- Tags are internal metadata. Tooltips should not expose raw tag names such as `physical`, `magical`, `bleed`, or `dot`. They should use natural player language: “`[physical]` damage,” “`[Bleed]` stacks,” “`[Burn]` effects,” etc. The engine maps those displayed terms to tags internally.

Multi-axis scope uses AND matching. `[Fire Magic]` skill scope and `[fire]` damage-type scope are distinct and can match different sources. Tooltips express the combined scope in one sentence.
