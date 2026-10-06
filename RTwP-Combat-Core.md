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

-   **Base Duration:** 1.2 seconds, tunable.
-   **Exceptions:** Movement, dodges, interrupts, and abilities tagged `No GCD` do not trigger the GCD.
-   **Visibility:** The UI must clearly show remaining GCD for the selected unit and party frames where useful.
-   **Pause Interaction:** Pause commands do not bypass the GCD. If a commanded action is legally usable outside the GCD, it may execute immediately. Otherwise, it waits until the unit can legally perform it.

## Telegraphs & Readability

All significant enemy actions and player abilities must communicate intent clearly. Readability trumps realism.

-   **AoE Indicators:** High-contrast shapes such as circles, cones, and rectangles.
-   **Threat Colors:** Warning states and imminent states should be visually distinct.
-   **Occlusion:** Important telegraphs should render clearly even when partially behind terrain.
-   **Audio Support:** Telegraphs should include audio cues where helpful.
-   **No Hidden Mechanics:** If an action can be reacted to, the player must be given a readable indication of it.
-   **Floating Text Feedback:** When an ability fails due to a target's immunity, floating text must appear above the target in the game world (e.g., "Immune: Poison", "Immune: Stun", "Immune: Dispel", "Immune: Interrupt") to provide immediate visual confirmation alongside the combat log.
-   **Information Gathering:** Enemy immunities are not revealed on the target frame by default. Revealing pre-emptive immunity transparency requires the use of a specific preparation/information-gathering skill (to be defined in [[Classless Characters]] or [[Equipment & Build Synergy]]). 

## Cast Bars & Casting States

Cast bars are part of the core combat simulation because they define timing, interrupts, and action locks.

-   **Visible Cast Times:** Major spells, heals, channels, and other timed abilities display cast bars.
-   **Full Cast Interruptibility:** A cast is interruptible for its full duration unless the cast or caster has an explicit uninterruptible property.
-   **Cast Locks:** While casting, a unit may be prevented from taking other actions unless an ability specifically allows it.
-   **Failure Feedback:** Failed casts must clearly state why they failed: interrupted, out of range, insufficient resource, on cooldown, disabled by status, etc.

## Positioning & Facing

Positioning matters, but it should not become a universal global damage tax.

-   **Melee vs Ranged:** Range matters for attacks, spells, and abilities.
-   **Line of Sight:** Ranged attacks and spells require line of sight unless an ability says otherwise.
-   **Facing Queries:** The combat system provides facing and position queries for skills that care about them.
-   **No Global Positional Bonuses:** There are no automatic global flanking, rear, blind spot, or height bonuses.
-   **Skill-Granted Positional Effects:** Positional bonuses exist only when granted by skills, passives, equipment, or status effects.
-   **Height Bonus Deferred:** Height-based modifiers are not part of the core MVP and may be revisited later.

Example future behavior:

> A skill may say, “Deal bonus damage when attacking from behind.” That is a skill-specific positional rule, not a global combat rule.

## Defensive Rolls

Dodge, parry, and block are defensive probability rolls, not resource costs.

-   **Percentage-Based:** Unless an ability explicitly guarantees or disables them, dodge, parry, and block resolve by percentage chance.
-   **Pseudo-Random Distribution (PRNG):** To prevent frustrating "bad luck" streaks (e.g., an enemy dodging three crucial attacks in a row), all avoidance and mitigation rolls use PRNG. The underlying probability shifts slightly after every success or failure to normalize the distribution over time, ensuring statistical fairness without removing the tension of RNG.
-   **No Default Stamina Cost:** Dodge, parry, and block do not consume Stamina unless an ability specifically says so.
-   **Dodge (Primary Avoidance):** Dodge is the primary avoidance stat used against default hit chance. It has a maximum cap, exact value TBD during balancing.
-   **Parry (Secondary Avoidance):** Parry acts as a secondary, lower-chance mitigation source evaluated after dodge. If a parry triggers, it **fully mitigates** the incoming damage.
-   **Block (Partial Mitigation):** If a block triggers, it **partially mitigates** the incoming damage.
-   **Counterplay Opportunities:** Both parry and block are open to creating counterplay opportunities, such as triggering a counter-attack, generating a resource, or applying a debuff to the attacker. Specific interactions will be defined during ability design.

## Threat & Aggro

Threat is the combat system’s targeting pressure layer. It is exposed to [[AI Directives]] and enemy behavior.

-   **Threat Tables:** Each enemy maintains a threat table of valid hostile units.
-   **Threat Generation:** Damage, healing, taunts, and explicit effects generate or modify threat.
-   **Default Targeting:** By default, an enemy targets the highest valid threat unless overridden by statuses, abilities, or behavior effects.
-   **Taunt Effects:** Taunt effects can force target, add threat, or set threat to a defined value.
-   **Threat Reduction:** Threat reduction, threat transfer, and threat decay are possible through abilities, gear, or status effects where explicitly defined.
-   **Inspectable Values:** Threat values must be inspectable in debug and usable by Directive conditions.
-   **No Class Assumptions:** Threat behavior emerges from builds, abilities, gear, and Directives—not from class labels.

## Pause Commands

Pause is a tactical tool for issuing immediate corrections. It is not a free-cast cheat and it does not bypass core combat legality.

When the game is paused, a Command Menu opens automatically. The same pause button cancels or backs out of the menu.

### Command Flow

1.  Pause the game.
2.  Command Menu appears.
3.  Select a party member from a simple scroll list.
4.  Select a command from a simple scroll list.
5.  Choose target, point, item, or ability if required.
6.  Queue the command.
7.  Continue issuing commands or unpause.

### Available Commands

-   **Move To:** Move to a point, ally, or enemy position.
-   **Attack Target:** Attack the selected target. This covers immediate focus needs during pause.
-   **Cast Ability:** Use a specific ability on self, target, or point as appropriate.
-   **Use Item:** Use a consumable or usable item.
-   **Hold Position:** Do not move. Other behavior may continue according to Directives unless further ordered.
-   **Retreat:** Automatically move a tunable long distance away from enemies using valid navigation.
-   **Stop / Cancel Order:** Clear queued pause commands and return the unit to normal [[AI Directives|Directive]] behavior.

### Command Rules

-   Pause commands temporarily override [[AI Directives]].
-   Commands still obey GCD, cast locks, resources, range, status locks, cooldowns, and ability availability.
-   Each unit can queue a maximum of **3 pause commands** for now.
-   A queue limit of **1 per unit** should be prototyped later to compare feel.
-   After queued commands complete or expire, the unit returns to normal Directive behavior.
-   Focus-like targeting during pause is handled by **Attack Target**.
-   Persistent focus logic belongs in [[AI Directives]].
-   Mark-type effects, such as a status that increases damage against a marked target, will be defined during ability design.

## Dual Resource System

The resource system is extensible. Stamina and Mana are the initial built-in resources, but the framework should allow additional resource types later if needed.

### Stamina

Stamina represents physical exertion and martial endurance.

-   **Baseline Maximum:** 100.
-   **Consumed By:** Physical and martial abilities that explicitly cost Stamina.
-   **Regeneration:** Regenerates quickly after a short delay.
-   **Modifier Support:** Maximum Stamina and regeneration can be modified by stats, gear, skills, or status effects where those systems specify it.
-   **Equipment Penalties:** Armor or equipment may add Stamina costs or regeneration penalties where explicitly defined by [[Equipment & Build Synergy]].
-   **Not a Defense Tax:** Stamina is not consumed by dodge, parry, or block unless an ability explicitly says so.

### Mana

Mana represents magical power and spellcasting reserve.

-   **Consumed By:** Spells, magical buffs, magical debuffs, healing magic, and other explicitly mana-cost abilities.
-   **Regeneration:** Regenerates more slowly than Stamina.
-   **Modifier Support:** Maximum Mana and regeneration are derived from stats, gear, skills, and other systems where specified.
-   **Restoration:** Mana may be restored by items, skills, or status effects where explicitly defined.

Hybrid abilities that use both Stamina and Mana may exist later, but they belong in ability design rather than this core resource definition.

### Resource Checks

-   Abilities declare required resource type and cost.
-   If a unit lacks sufficient resource, the action is blocked.
-   Resource insufficiency must be clearly communicated through UI, audio, and combat log feedback.

## Hit Resolution

Hit chance should be important, but it should not become the primary gate for all tactical utility.

-   **Default Hit Chance:** 100%.
-   **Avoidance:** Default hit chance is reduced by the target’s Dodge chance.
-   **Accuracy Modifiers:** Accuracy effects may increase hit chance where defined.
-   **Clamping:** Final hit chance is normally clamped between 0% and 100% unless a special rule says otherwise.

Example:

```text
Base Hit Chance: 100%
Target Dodge: 12%
Accuracy Modifiers: +0%
Final Hit Chance: 88%