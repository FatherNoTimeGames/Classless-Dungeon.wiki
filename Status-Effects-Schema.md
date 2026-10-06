
---

# STATUS EFFECTS SCHEMA — Current Full Text

```markdown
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

-   Modify movement speed.
-   Modify cast time.
-   Modify damage dealt.
-   Modify damage taken.
-   Modify threat generation.
-   Modify resource regeneration.
-   Disable ability categories.
-   Block resource regeneration.

### Periodic Effects

-   **periodic:** True if the status applies an effect over time.
-   **periodic_interval:** Time between ticks.
-   **periodic_action:** What happens each tick.
    -   Damage
    -   Heal
    -   Resource drain
    -   Resource gain
    -   Apply another status
-   **periodic_amount:** Base amount used by the periodic action.
-   **periodic_scaling:** Optional source used for scaling, such as caster stats or weapon damage.

### Tags

-   **tags:** Machine-readable labels used by UI, abilities, and [[AI Directives]].

Example tags:

-   `control`
-   `movement_lock`
-   `silence`
-   `stun`
-   `fear`
-   `poison`
-   `bleed`
-   `magic`
-   `physical`
-   `undispellable`
-   `boss_immune`

### Dispel Rules

-   **dispellable:** True or false.
-   **dispel_categories:** Categories of dispel effects that can remove this status.

The exact dispel category framework is deferred until stat scaling and ability design are discussed in [[Classless Characters]].

Likely categories to consider later:

-   Physical
-   Magic
-   Hybrid or source-based categories if needed

### Source Tracking

-   **source_unit:** Unit that applied the status.
-   **source_ability:** Ability, item, trap, or effect that applied the status.
-   **source_timestamp:** Time of application, if needed for sorting or resolution.

Source tracking is important for:

-   combat log clarity,
-   damage attribution,
-   dispel logic,
-   behavior overrides such as fleeing from the source,
-   Directive conditions.

### Behavior Overrides

-   **behavior_override:** Registered behavior type used while the status is active.
-   **on_remove_behavior:** Registered behavior type used when the status ends.

These fields allow statuses to temporarily override normal behavior without using opaque Callables.

Example:

```markdown
Fear:
  behavior_override: flee_from_source
  on_remove_behavior: resume_directives