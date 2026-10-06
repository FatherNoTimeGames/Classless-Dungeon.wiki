[[Home]] > [[RTwP Combat Core]] > [[Status Effects Schema]]

# Status Effects Schema

This page defines the data fields and behavior rules used when authoring status effects in **Classes Dungeon**. Status effects are runtime state modifiers applied by abilities, equipment, enemies, traps, environmental effects, and other systems.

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