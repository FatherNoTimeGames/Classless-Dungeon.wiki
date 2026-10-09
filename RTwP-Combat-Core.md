[[Home]] > [[RTwP Combat Core]]

# RTwP Combat Core

This page defines the real-time-with-pause simulation layer. All combat interactions—player, ally, enemy, environmental—are governed by these rules. This system must be stable before [[Classless Characters]], [[AI Directives]], [[Equipment & Build Synergy]], and [[Enemy Design & Threat]] can be meaningfully built.

## Subpages

- [[Buffs List]]
- [[Debuffs List]]
- [[Status Effects Schema]]
- [[Combat Log UI]]

## Global Cooldown

The GCD prevents ability spam while enabling fluid combos. It is a soft cooldown applied per-unit after most actions.

- **Base Duration:** 1.2 seconds, tunable.
- **Exceptions:** Movement, dodges, interrupts, and abilities tagged `No GCD` do not trigger the GCD.
- **Visibility:** The UI must clearly show remaining GCD for the selected unit and party frames where useful.
- **Pause Interaction:** Pause commands do not bypass the GCD. If a commanded action is legally usable outside the GCD, it may execute immediately. Otherwise, it waits until the unit can legally perform it.

## Telegraphs & Readability

All significant enemy actions and player abilities must communicate intent clearly. Readability trumps realism.

- **AoE Indicators:** High-contrast shapes such as circles, cones, and rectangles.
- **Threat Colors:** Warning states and imminent states should be visually distinct.
- **Occlusion:** Important telegraphs should render clearly even when partially behind terrain.
- **Audio Support:** Telegraphs should include audio cues where helpful.
- **No Hidden Mechanics:** If an action can be reacted to, the player must be given a readable indication of it.
- **Floating Text Feedback (Resists vs Immunities):**
  - *Damage:* Enemies are never 100% immune to damage. If an attack hits a heavy resistance, floating text or the combat log should indicate **"Resisted"** (or show reduced damage numbers). If it hits a vulnerability, it indicates **"Vulnerable"**.
  - *Status/CC:* If a status effect or crowd control ability fails due to a target's complete immunity (or Boss Threshold), floating text must appear above the target (e.g., "Immune: Stun", "Immune: Charm") to provide immediate visual confirmation.
- **Information Gathering:** Enemy resistances and immunities are not revealed on the target frame by default. The **Scout / Perception** skill (see [[Skills & Proficiencies]]) reveals per-enemy information during a mission. A **Hub Intel Upgrade** (see [[Hub & Persistence]]) reveals general enemy information about a mission before the expedition begins.

## Cast Bars & Casting States

Cast bars are part of the core combat simulation because they define timing, interrupts, and action locks.

- **Visible Cast Times:** Major spells, heals, channels, and other timed abilities display cast bars.
- **Full Cast Interruptibility:** A cast is interruptible for its full duration unless the cast or caster has an explicit uninterruptible property.
- **Cast Locks:** While casting, a unit may be prevented from taking other actions unless an ability specifically allows it.
- **Failure Feedback:** Failed casts must clearly state why they failed: interrupted, out of range, insufficient resource, on cooldown, disabled by status, etc.

## Positioning & Facing

Positioning matters, but it should not become a universal global damage tax.

- **Melee vs Ranged:** Range matters for attacks, spells, and abilities.
- **Line of Sight:** Ranged attacks and spells require line of sight unless an ability says otherwise.
- **Facing Queries:** The combat system provides facing and position queries for skills that care about them.
- **No Global Positional Bonuses:** There are no automatic global flanking, rear, blind spot, or height bonuses.
- **Skill-Granted Positional Effects:** Positional bonuses exist only when granted by skills, passives, equipment, or status effects.
- **Height Bonus Deferred:** Height-based modifiers are not part of the core MVP and may be revisited later.

Example future behavior:

> A skill may say, "Deal bonus damage when attacking from behind." That is a skill-specific positional rule, not a global combat rule.

## Defensive Rolls

When an incoming attack successfully bypasses a target's Dodge (Avoidance), it is evaluated against secondary mitigation layers in the following strict order: Parry, Block, and finally Armor/Resistance.

- **Dodge (Primary Avoidance):** Governed by **AGI** and **Light Armor proficiency**. If Dodge triggers, the attack is fully avoided. (See [[Stat Math & Derived Values]] for exact formulas and caps).
- **Parry (Secondary Avoidance):** Governed strictly by the target's **equipped Weapon Skill Level**.
  - *Formula:* `Weapon Skill Level × 0.5`. Cap: 25%.
  - *Effect:* If Parry triggers, it **fully mitigates** the incoming damage. A character may unlock a passive ability (via [[Abilities & Spells]]) that grants a free counter-attack or GCD reset upon a successful Parry.
- **Block (Partial Mitigation):** Governed by the **Block Rating** of an equipped Shield.
  - *Formula:* `Shield Block Rating / 2`. 
  - *Effect:* If Block triggers, it **mitigates 50%** of the incoming damage. 
- **Armor (Physical Mitigation):** Applied after avoidance rolls. Governed by equipped Armor pieces and **Heavy Armor proficiency**.
  - *Formula:* `(Total Armor Rating / 2) + (Heavy Armor Skill Level × 0.5)`. Cap: 75%.
  - *Effect:* Reduces incoming Physical damage (Slash, Pierce, Blunt) by the calculated percentage.
- **Magic Resistance (Elemental Mitigation):** Applied against magical damage (Fire, Frost, etc.).
  - *Blanket Mitigation:* Governed by **WIS** (`WIS × 1.5`, Cap 40%). Applies to all elemental damage types.
  - *Specific Mitigation:* Specific elemental resistances (e.g., +20% Fire Resist) are not derived from stats. They are granted exclusively by specific gear affixes, passives, or status effects.
  - *Total Element Cap:* The sum of Blanket and Specific resistance for any single element is capped at **75%**.
- **Critical Strikes:** Critical strike chance is governed by the attacker's **LCK** and applies universally. A defender's **Anti-Crit** (granted by armor proficiency) reduces incoming critical strike chance before the damage calculation occurs.

## Threat & Aggro

Threat is the combat system's targeting pressure layer. It is exposed to [[AI Directives]] and enemy behavior.

- **Threat Tables:** Each enemy maintains a threat table of valid hostile units.
- **Threat Generation:** Damage, healing, taunts, and explicit effects generate or modify threat.
- **Default Targeting:** By default, an enemy targets the highest valid threat unless overridden by statuses, abilities, or behavior effects.
- **Taunt Effects:** Taunt effects can force target, add threat, or set threat to a defined value.
- **Threat Reduction:** Threat reduction, threat transfer, and threat decay are possible through abilities, gear, or status effects where explicitly defined.
- **Inspectable Values:** Threat values must be inspectable in debug and usable by Directive conditions.
- **No Class Assumptions:** Threat behavior emerges from builds, abilities, gear, and Directives—not from class labels.

## Pause Commands

Pause is a tactical tool for issuing immediate corrections. It is not a free-cast cheat and it does not bypass core combat legality.

When the game is paused, a Command Menu opens automatically. The same pause button cancels or backs out of the menu.

### Command Flow

1. Pause the game.
2. Command Menu appears.
3. Select a party member from a simple scroll list.
4. Select a command from a simple scroll list.
5. Choose target, point, item, or ability if required.
6. Queue the command.
7. Continue issuing commands or unpause.

### Available Commands

- **Move To:** Move to a point, ally, or enemy position.
- **Attack Target:** Attack the selected target. This covers immediate focus needs during pause.
- **Cast Ability:** Use a specific ability on self, target, or point as appropriate.
- **Use Item:** Use a consumable or usable item. Items are drawn from the shared party inventory (see [[Classless Characters]]).
- **Hold Position:** Do not move. Other behavior may continue according to Directives unless further ordered.
- **Retreat:** Automatically move a tunable long distance away from enemies using valid navigation.
- **Stop / Cancel Order:** Clear queued pause commands and return the unit to normal [[AI Directives]] behavior.

### Command Rules

- Pause commands temporarily override AI Directives.
- Commands still obey GCD, cast locks, resources, range, status locks, cooldowns, and ability availability.
- Each unit can queue a maximum of **3 pause commands** for now.
- A queue limit of **1 per unit** should be prototyped later to compare feel.
- After queued commands complete or expire, the unit returns to normal Directive behavior.
- Focus-like targeting during pause is handled by **Attack Target**.
- Persistent focus logic belongs in AI Directives.
- Mark-type effects, such as a status that increases damage against a marked target, will be defined during ability design.

## Dual Resource System

The resource system is extensible. Stamina and Mana are the initial built-in resources, but the framework should allow additional resource types later if needed. Full definitions live in [[Resources: Stamina & Mana]].

### Stamina

Stamina represents physical exertion and martial endurance.

- **Baseline Maximum:** 100.
- **Consumed By:** Physical and martial abilities that explicitly cost Stamina.
- **Regeneration:** Regenerates quickly after a short delay; faster than Mana regeneration.
- **No Stat Governance:** No core stat governs Stamina capacity or regeneration. Modifications come only from explicit gear, skills, or status effects where those systems specify it.
- **Equipment Penalties:** Armor or equipment may add Stamina costs or regeneration penalties where explicitly defined by [[Equipment & Build Synergy]].
- **Not a Defense Tax:** Stamina is not consumed by dodge, parry, or block unless an ability explicitly says so.

### Mana

Mana represents magical power and spellcasting reserve.

- **Consumed By:** Spells, magical buffs, magical debuffs, healing magic, and other explicitly mana-cost abilities.
- **Regeneration:** Regenerates more slowly than Stamina. Scales with **WIS**.
- **Maximum Mana:** Scales with **INT**.
- **Modifier Support:** Maximum Mana and regeneration can additionally be modified by gear, skills, or status effects where specified.
- **Restoration:** Mana may be restored by items, skills, or status effects where explicitly defined.

Hybrid abilities that use both Stamina and Mana may exist later, but they belong to ability design rather than this core resource definition.

### Resource Checks

- Abilities declare required resource type and cost.
- If a unit lacks sufficient resource, the action is blocked.
- Resource insufficiency must be clearly communicated through UI, audio, and combat log feedback.

## Hit Resolution

Hit chance should be important, but it should not become the primary gate for all tactical utility. Accuracy is not a static value; it is a measure of a character's mastery with their equipped tools.

- **Accuracy (Attacker):** Derived directly from the attacker's active Skill Level (e.g., Level 15 *Sword* = 15 Accuracy when swinging a sword; Level 15 *Fire Magic* = 15 Accuracy when casting direct Fire spells). See [[Skills & Proficiencies]].
- **Accuracy Modifiers:** Gear, statuses, or abilities may grant flat Accuracy bonuses that add to the Skill Level-derived value.
- **Avoidance (Defender):** The target's Dodge Chance, derived from **AGI** and **Light Armor proficiency**. Protects against both physical attacks and projectile magic. AoE/ground-targeted effects cannot be dodged.
- **Resolution Formula:** Final Hit Chance = 100% + Attacker Accuracy − Defender Dodge Chance.
- **Clamping:** Final hit chance is always clamped between **5% and 95%**. No attack is ever guaranteed to hit, and no attack is ever guaranteed to miss.
- **No Double-RNG:** If an ability explicitly states it applies a status "On Hit", the status is guaranteed to apply as long as the initial hit roll succeeds. There is no secondary proc roll.
- **Magic vs Physical:** Projectile magic uses the same Accuracy-vs-Dodge roll, with Accuracy derived from the magic school skill. AoE magic always hits and is instead mitigated by Magic Resistance (**WIS**). See [[Core Stats & Progression]].

Example:

```
Attacker Accuracy (Sword Skill Level 15 + 0 modifiers): 15
Target Dodge (AGI + Light Armor): 25%
Final Hit Chance: 100% + 15 - 25 = 90%
```