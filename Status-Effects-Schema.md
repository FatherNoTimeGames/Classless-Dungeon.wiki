[[Home]] > [[RTwP Combat Core]] > [[Status Effects Schema]]

# Status Effects Schema

This page defines the data fields and behavior rules used when authoring status effects in **Classes Dungeon**. S[[Home]] > [[RTwP Combat Core]] > [[Status Effects Schema]]

# Status Effects Schema

This page defines the data fields and behavior rules used when authoring status effects in **Classes Dungeon**. Status effects are runtime state modifiers applied by abilities, equipment, enemies, traps, environmental effects, and other systems.

Individual status catalogs will later live in [[Buffs List]] and [[Debuffs List]].

## Dev UI Field List (Godot Inspector Order)

When creating a new `StatusEffect` Resource in the Godot Inspector, fields should appear in this order. Fields indented beneath a parent field only appear when the specified condition is met. Optional feature modules are hidden by default and only appear when added to the `features` array.

* `id` (StringName)
* `display_name` (String)
* `description` (String)
* `category` (Enum: Buff, Debuff, Neutral)
* `tags` (Array[StringName])
* `duration_type` (Enum: Timed, Until Removed, Until Trigger)
    * `duration` (Float) *(Shows if duration_type == Timed)*
* `stack_mode` (Enum: None, Refresh, Stack, Independent)
    * `max_stacks` (Int) *(Shows if stack_mode == Stack)*
    * `max_instances` (Int) *(Shows if stack_mode == Independent)*
* `modifiers` (Array[StatModifier Resource])
* `targeting_state` (Enum: Normal, Stealthed, Untargetable, Forced Target)
* `dispellable` (Bool)
    * `dispel_school` (Enum: Physical, Magic, Hybrid, etc.) *(Shows if dispellable == true)*
* `behavior_override` (Enum: None, Flee, Attack Source, Stun, Silence, Charm)
    * `on_remove_behavior` (Enum) *(Shows if behavior_override != None)*
* `visibility` (Enum: Visible, Hidden, Debug)
* `vfx_reference` (Resource)
* `sfx_reference` (AudioStream)
* `features` (Array[Enum: Periodic, Shield, Breaks])
    * `periodic_interval` (Float) *(Shows if features includes Periodic)*
    * `periodic_action` (Enum: Damage, Heal, Resource Drain, Resource Gain, Apply Status) *(Shows if features includes Periodic)*
        * `periodic_amount` (Float) *(Shows if action == Damage, Heal, or Resource)*
        * `periodic_scaling` (Enum/Resource) *(Shows if action == Damage or Heal)*
        * `periodic_resource_type` (Enum: Stamina, Mana) *(Shows if action == Resource Drain/Gain)*
        * `periodic_apply_status` (StatusEffect Resource) *(Shows if action == Apply Status)*
    * `absorb_amount` (Float) *(Shows if features includes Shield)*
    * `absorb_categories` (Array[Enum: Damage Type]) *(Shows if features includes Shield)*
    * `remove_on_deplete` (Bool) *(Shows if features includes Shield)*
    * `break_on_damage_taken` (Bool) *(Shows if features includes Breaks)*
    * `break_on_action_taken` (Bool) *(Shows if features includes Breaks)*
    * `break_on_cast` (Bool) *(Shows if features includes Breaks)*
    * `break_on_movement` (Bool) *(Shows if features includes Breaks)*
    * `break_on_health_threshold` (Bool) *(Shows if features includes Breaks)*
        * `health_threshold_value` (Float) *(Shows if break_on_health_threshold == true)*
    * `break_on_resource_threshold` (Bool) *(Shows if features includes Breaks)*
        * `resource_threshold_value` (Float) *(Shows if break_on_resource_threshold == true)*
        * `resource_type` (Enum: Stamina, Mana) *(Shows if break_on_resource_threshold == true)*
    * `break_on_source_death` (Bool) *(Shows if features includes Breaks)*
    * `break_on_area_exit` (Bool) *(Shows if features includes Breaks)*

---

## Detailed Field Descriptions

### Core Identity

* **id:** Unique internal identifier used by the combat engine and [[AI Directives]].
* **display_name:** Player-facing name shown in tooltips, combat log, and UI panels.
* **description:** Tooltip description explaining what the status does in plain language.
* **category:** Determines UI color coding and sorting. Buff, Debuff, or Neutral.
* **tags:** Machine-readable labels used by abilities, dispels, immunities, and [[AI Directives]]. Examples: `control`, `silence`, `poison`, `bleed`, `magic`, `physical`, `boss_immune`.

### Duration & Stacking

* **duration_type:** Defines how the status ends.
    * `Timed`: Ends after a set duration expires.
    * `Until Removed`: Persists until removed by a dispel, ability, or rule.
    * `Until Trigger`: Persists until a defined break condition is met (requires at least one Break Condition).
* **duration:** Base duration in seconds. Only relevant for `Timed` durations.
* **stack_mode:** Defines how multiple applications of the same status interact.
    * `None`: New applications are ignored while the status is active.
    * `Refresh`: New applications reset the duration to full.
    * `Stack`: New applications add stacks up to a maximum.
    * `Independent`: Multiple separate instances exist simultaneously.
* **max_stacks:** Maximum number of stacks when `stack_mode == Stack`.
* **max_instances:** Maximum number of simultaneous independent instances when `stack_mode == Independent`.

### Modifiers

* **modifiers:** Array of `StatModifier` Resources applied while the status is active. Each modifier defines a target stat, an operation (add, multiply, set), and a value. Examples: modify movement speed, cast time, damage dealt, damage taken, threat generation, resource regeneration, or disable ability categories.

### Targeting & Dispel

* **targeting_state:** Defines how the combat simulator and player UI handle targeting this unit.
    * `Normal`: Standard targeting rules apply.
    * `Stealthed`: Unit is hidden from enemy AI and player reticles unless detected.
    * `Untargetable`: Unit cannot be targeted by single-target attacks or spells.
    * `Forced Target`: Enemies are forced to target this unit, overriding standard threat logic.
* **dispellable:** Whether the status can be removed by dispel effects.
* **dispel_school:** Which category of dispel effect can remove this status. Examples: Physical, Magic, Hybrid. Exact framework deferred to [[Classless Characters]] stat scaling.

### Behavior & Visibility

* **behavior_override:** Registered behavior type that overrides normal behavior while the status is active. Examples: `None`, `Flee`, `Attack Source`, `Stun`, `Silence`, `Charm`.
* **on_remove_behavior:** Registered behavior type triggered when the status is removed. Defaults to `Resume Directives`. Only shown if `behavior_override != None`.
* **visibility:** Determines whether the status appears in UI panels.
    * `Visible`: Shown in target/party frames.
    * `Hidden`: Not shown in UI but still active in simulation.
    * `Debug`: Only visible in debug overlays.
* **vfx_reference:** Visual effect, overlay, or decal applied to the unit or environment while the status is active.
* **sfx_reference:** Sound effect played on application, tick, or removal.

### Features Overview

* **features:** Array that controls which optional feature modules are active for this status. Adding `Periodic`, `Shield`, or `Breaks` to this array reveals the corresponding fields in the Inspector. This keeps the UI clean by hiding optional modules that are not in use.

### Periodic Effects

*Only visible when `features` includes `Periodic`.*

* **periodic_interval:** Time in seconds between each periodic tick.
* **periodic_action:** What happens each tick.
    * `Damage`: Deals damage to the affected unit.
    * `Heal`: Heals the affected unit.
    * `Resource Drain`: Drains a resource from the affected unit.
    * `Resource Gain`: Restores a resource to the affected unit.
    * `Apply Status`: Applies another status effect to the affected unit.
* **periodic_amount:** Base amount used by the periodic action. Shown for Damage, Heal, Resource Drain, and Resource Gain.
* **periodic_scaling:** Optional source used for scaling the periodic amount, such as caster stats or weapon damage. Shown for Damage and Heal.
* **periodic_resource_type:** Which resource is drained or gained. Shown for Resource Drain and Resource Gain.
* **periodic_apply_status:** Reference to the `StatusEffect` Resource applied each tick. Shown for Apply Status.

### Shields & Absorbs

*Only visible when `features` includes `Shield`.*

* **absorb_amount:** Base amount of damage this shield can absorb before depleting.
* **absorb_categories:** Types of damage this shield can absorb. Examples: Physical, Magic, All.
* **remove_on_deplete:** If true, the status is automatically removed when `absorb_amount` reaches zero.

### Break Conditions

*Only visible when `features` includes `Breaks`.*

Break conditions define triggers that end the status prematurely. At least one break condition should be enabled if `duration_type == Until Trigger`.

* **break_on_damage_taken:** Status is removed when the affected unit takes damage.
* **break_on_action_taken:** Status is removed when the affected unit takes any action (attack, cast, move, use item).
* **break_on_cast:** Status is removed when the affected unit starts or completes a cast.
* **break_on_movement:** Status is removed when the affected unit moves.
* **break_on_health_threshold:** Status is removed when the affected unit's health crosses a threshold.
    * **health_threshold_value:** The health percentage that triggers removal.
* **break_on_resource_threshold:** Status is removed when a resource crosses a threshold.
    * **resource_threshold_value:** The resource percentage that triggers removal.
    * **resource_type:** Which resource to monitor (Stamina or Mana).
* **break_on_source_death:** Status is removed when the unit that applied it dies.
* **break_on_area_exit:** Status is removed when the affected unit leaves a defined area.

---

## Source Tracking (Runtime Data)

*Note: These fields are not authored in the Inspector. They are populated by the combat engine at runtime.*

* **source_unit:** Unit that applied the status.
* **source_ability:** Ability, item, trap, or effect that applied the status.
* **source_timestamp:** Time of application, used for sorting and resolution order.

## Registered Behavior Types

Behavior overrides use registered behavior handlers rather than raw function references (Callables). The full behavior type list will grow as active abilities, enemy behaviors, and [[AI Directives]] are designed.

Current examples: `None`, `Flee`, `Attack Source`, `Stun`, `Silence`, `Charm`, `Resume Directives`.

## Callables and Authored Content

Authored status data should avoid opaque Callables. Use structured data fields, registered behavior types, documented behavior components, and explicit conditions/actions. Advanced modding may eventually support custom behavior scripts, but those scripts should implement a known interface rather than relying on arbitrary hidden function pointers.tatus effects are runtime state modifiers applied by abilities, equipment, enemies, traps, environmental effects, and other systems.

Individual status catalogs will later live in [[Buffs List]] and [[Debuffs List]].

## Core Status Fields

When adding a new status effect in the dev UI, the following fields should be available.

### Identity
-   **id:** Unique internal identifier.
-   **display_name:** Player-facing name.
-   **description:** Tooltip description.
-   **category:** Buff, debuff, or neutral.

### Duration
-   **duration:** Base duration in seconds.
-   **duration_type:** Defines how the status ends.
    -   `timed`: Ends after duration expires.
    -   `until_removed`: Persists until removed by an effect or rule.
    -   `until_trigger`: Persists until a defined trigger occurs.

### Stacking
-   **stack_mode:** Defines how multiple applications behave.
    -   `none`: New applications are ignored.
    -   `refresh`: New applications reset duration.
    -   `stack`: Adds stacks up to a maximum.
    -   `independent`: Multiple separate instances may exist.
-   **max_stacks:** Maximum number of stacks if stack mode uses stacks.

### Modifiers
-   **modifiers:** List of stat or system modifiers applied while the status is active.

Examples:
-   Modify movement speed, cast time, damage dealt/taken.
-   Modify threat generation or resource regeneration.
-   Disable ability categories or block resource regeneration.

### Absorb & Shields
-   **absorb_amount:** Base amount of damage this status can absorb before depleting.
-   **absorb_categories:** Types of damage this shield can absorb (e.g., Physical, Magic, All).
-   **remove_on_deplete:** Boolean. If true, the status is automatically removed when absorb_amount reaches 0.

### Periodic Effects
-   **periodic:** True if the status applies an effect over time.
-   **periodic_interval:** Time between ticks.
-   **periodic_action:** What happens each tick (Damage, Heal, Resource drain, Resource gain, Apply another status).
-   **periodic_amount:** Base amount used by the periodic action.
-   **periodic_scaling:** Optional source used for scaling, such as caster stats or weapon damage.

### Targeting Rules
Defines how the combat simulator and player UI handle targeting this unit.
-   **targetable:** Boolean. If false, the unit cannot be targeted by standard attacks or spells.
-   **stealthed:** Boolean. If true, the unit is hidden from enemy AI and player reticles unless detected.
-   **forced_target:** Boolean. If true, enemies are forced to target this unit (overrides standard threat logic).

### Tags
-   **tags:** Machine-readable labels used by UI, abilities, and [[AI Directives]].
    -   Examples: `control`, `movement_lock`, `silence`, `stun`, `fear`, `poison`, `bleed`, `magic`, `physical`, `undispellable`, `boss_immune`.

### Dispel Rules
-   **dispellable:** True or false.
-   **dispel_categories:** Categories of dispel effects that can remove this status (e.g., Physical, Magic). *Exact framework deferred to [[Classless Characters]].*

### Source Tracking
-   **source_unit:** Unit that applied the status.
-   **source_ability:** Ability, item, trap, or effect that applied the status.
-   **source_timestamp:** Time of application.

### Behavior Overrides
-   **behavior_override:** Registered behavior type used while the status is active (e.g., `flee_from_source`).
-   **on_remove_behavior:** Registered behavior type used when the status ends (e.g., `resume_directives`).

### Visibility
-   **visibility:** Visible to player, Hidden, or Debug only.
-   **vfx_reference:** Visual effect, overlay, or decal applied to the unit/environment.
-   **sfx_reference:** Sound effect for application, tick, or removal.

## Registered Behavior Types

Behavior overrides should use registered behavior handlers rather than raw function references (Callables).
Examples: `none`, `stun_lock`, `silence_casting`, `flee_from_source`, `force_idle`, `force_attack_target`, `resume_directives`.

## Conditional Removal

Optional triggers that end a status prematurely.
-   On damage taken / dealt
-   On action taken / cast started / cast completed
-   On movement / health threshold / resource threshold
-   On absorb depleted / another status applied / source death / area exit

## Callables and Authored Content

Authored status data should avoid opaque Callables. Use structured data fields, registered behavior types, documented behavior components, and explicit conditions/actions.