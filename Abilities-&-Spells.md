[[Home]] > [[Classless Characters]] > [[Abilities & Spells]]

# Abilities & Spells

This page defines executable actions and spells. Unlike [[Skills & Proficiencies]] (which represent broad training), Abilities are specific moves (e.g., *Strong Strike, Fireball, Mending Light*). Their power scales with the character's Stats, Gear, and the level of the associated Skill. The authored catalog, including V1 prototype test data, lives in [[Ability List]].

## Known, Not Equipped

Abilities, once learned, are permanently **known**. There is no equipping of abilities: the 10-slot hotbar is purely a quick-access convenience for real-time play, and every known ability remains usable at any time through the Pause Menu Command Menu (see [[Classless Characters]]). Learning, hotbar placement, and combat legality are separate concerns.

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

## Action Completion and XP Eligibility

XP is awarded for successfully executed qualifying casts/actions. Failed or cancelled casts and ineffective repetition earn no XP. A qualifying ability that executes but misses through evasion or hit calculation still earns XP: a missed attack is distinct from a cast that never successfully executes. See [[Skills & Proficiencies]].

Most, ideally all, activated combat abilities respect the GCD, including those with their own cooldown. Off-GCD and personally cooled exceptions should be rare and can have explicitly authored/tuned XP rules. A common GCD-only XP award, bounded cooldown bonus, and tuned exceptions are now the agreed provisional structure; exact numerical tuning remains open. Personal cooldowns run concurrently with the shared GCD; do not add their durations. Prefer mission-appropriate cooldowns generally no longer than roughly 1 minute; this is a guideline rather than a hard cap. Auto-attacks retain their independent timer and effective-interval-normalized award. See [[Skills & Proficiencies]].

## Damage Classification Tags

Every damage-dealing ability, spell, auto-attack, and periodic damage effect has an innate damage classification used by the engine for broad effects, conversion effects, mitigation routing, and combat log clarity.

The two damage classifications are:

- **Physical**
  - Includes Slash, Pierce, and Blunt damage.
  - Includes physical DoTs such as Bleed unless authored otherwise.
  - Normally mitigated by Armor.
- **Magical**
  - Includes Fire, Frost, Lightning, Holy, Nature, Dark, and generic magic damage.
  - Includes magical DoTs such as Burn unless authored otherwise.
  - Normally mitigated by Magic Resistance.

Rules:

- **Engine-facing, not tooltip-facing.** The engine may use `physical` and `magical` tags, but player-facing tooltips should say “physical damage” or “magic damage,” not raw tag names.
- **Mixed damage is allowed.** An ability or weapon may deal both physical and magical damage through Split Calculation or authored hybrid damage pockets. In that case, each damage pocket carries its own classification. A mixed-damage source may therefore satisfy both physical and magical effects for the relevant portion of its damage.
- **Conversion effects change classification.** An effect such as “All physical damage you deal converts to magic damage” changes the affected damage pocket’s classification from physical to magical for mitigation, tagging, and broad matching.
- **Default conversion behavior:** converted damage is mitigated as magic damage. Specific elemental resistances do not apply unless the converted damage also has an authored element. Generic magic damage is mitigated by blanket Magic Resistance only.
- **Mitigation exceptions are re-evaluated after conversion.** For example, Bleed normally ignores Armor because it is a physical DoT. If Bleed is converted to magic damage, it no longer uses the Armor exception unless the converting effect explicitly preserves it or the status is separately authored to ignore Magic Resistance. This is a tuning-sensitive interaction and should be tested before broad conversion effects are finalized.
- **Heals, buffs, debuffs, utility, threat, and resource effects are not damage classifications** unless they deal damage. A heal may be magical in flavor, but it does not count as “magic damage” unless an ability explicitly deals damage.
- **V1 authoring requirement:** every damaging V1 ability should be tagged with its innate classification, either `physical`, `magical`, or both if it has mixed damage pockets.

Examples:

- *Severing Arc* deals Slash/Pierce damage and applies Bleed. Its damage classification is physical.
- *Fireball* deals Fire damage and applies Burn. Its damage classification is magical.
- *Radiant Rebuke* deals Holy damage. Its damage classification is magical.
- A staff auto-attack may deal Blunt/Magic damage. Its physical pocket is physical, and its magic pocket is magical.
- “All physical damage you deal converts to magic damage” would convert the physical portion of a staff auto-attack, but would not retroactively change already-magical damage pockets unless the effect explicitly says all damage converts.

## Discovery & Default Spells

- **Martial/Utility Discovery:** Reaching specific milestones in a Skill *reveals* new Abilities in the character's sheet, making them available to learn. The character has proven they understand the physical concepts required to execute the skill.
- **Universal Martial Baseline:** Every weapon skill (melee and ranged) grants **Strong Strike** at Skill Level 1: a guaranteed-hit, 1.2× damage modifier applied to the next auto-attack. It works for both melee and ranged weapons and applies Skill XP only to the equipped weapon's weapon skill. Thematic per-weapon upgrades to Strong Strike arrive at later thresholds (see [[Ability List]]).
- **Universal Starting Spells:** Every recruit begins knowing the Level 1 default spell of every magic skill, so magical pivots are always viable from hire and switching schools mid-campaign never strands a character.
- **Magic Defaults & Cantrip Guideline:** In addition, every magic Skill grants at least **one Level 1 spell unlocked by default** upon hiring or learning the skill. This default spell should be designed as a low-mana-cost filler. 
  - For *damage-themed* magic schools (e.g., Fire, Frost), this default spell is a damaging cantrip. 
  - For *healing-themed* magic schools (e.g., Light, Nature), this default spell is a low-capacity, low-mana-cost heal or Heal-over-Time (HoT).
  - This gives staff (melee magic weapon) users a reason and a means to cast from range, and gives all casters a cheap filler between high-cost casts.

## Threshold Choice Structure

- At **Skill Level 2**, and intended for future thresholds, the player chooses between an **Active ability**, a **Passive ability**, or — at thresholds beyond Level 2 — an **upgrade or modified version of an already-known ability**.
- At Skill Level 2 specifically, **Strong Strike upgrades are excluded** from the choice pool.

## Ability Points (Mastery)

To avoid rigid talent trees or arbitrary roguelike choices, abilities are acquired through a deliberate mastery system.
- Upon leveling up, characters gain **Ability Points**.
- To actually add a discovered ability to their usable repertoire, or to rank up an existing ability, the player must spend an Ability Point. This forces the player to read the ability's tooltip and make a deliberate choice about their build.

## Mid-Run Leveling

Leveling up and spending Ability Points can be done at any time, including during an active dungeon expedition, via a sub-menu in the Character Sheet. This allows players to adapt to dungeon threats on the fly by mastering newly discovered abilities mid-run.

## Passives

Passive abilities are acquired the exact same way as active abilities (via discovery and Ability Points). There is no artificial limit to how many passives a character can equip; the only limit is how many Ability Points the player is willing to spend on them.