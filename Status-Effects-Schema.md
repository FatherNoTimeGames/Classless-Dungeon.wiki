[[Home]] > [[RTwP Combat Core]] > [[Status Effects Schema]]

# Status Effects Schema

This page defines the data fields and behavior rules used when authoring status effects in **Classless Dungeon**. Status effects are runtime state modifiers applied by abilities, equipment, enemies, traps, environmental effects, and other systems.

Individual status catalogs will later live in [[Buffs List]] and [[Debuffs List]].

## Dev UI Field List (Godot Inspector Order)

When creating a new `StatusEffect` Resource in the Godot Inspector, fields should appear in this order. Fields indented beneath a parent field only appear when the specified condition is met. Optional feature modules are hidden by default and only appear when added to the `features` array.

- `id` (StringName): Unique internal identifier used by the combat engine, [[AI Directives]], and specific targeting (e.g., an Antidote item referencing the `debuff_poison` id).
- `display_name` (String): Player-facing name shown in tooltips, combat log, and UI panels.
- `description` (String): Tooltip description explaining what the status does in plain language.
- `category`(Enum: Buff, Debuff, Neutral): Determines UI color coding and sorting.
  - _Buff_: Beneficial effect, shown in green.
  - _Debuff_: Detrimental effect, shown in red.
  - _Neutral_: Neither beneficial nor detrimental, shown in grey. Examples: Marked, Channeling, Detected, Mounted.
- `tags` (Array[StringName]): Machine-readable labels used for broad categorization and querying by abilities, dispels, and [[AI Directives]]. Examples: `control`, `silence`, `dot`, `magic`, `physical`, `curse`, `disease`, `undispellable`. _(Note: Specific effects like Poison, Bleed, or Burn are distinct Status Effects referenced directly by their `id`, rather than being broad tags)._
- `duration_type`(Enum: Timed, Until Removed, Until Trigger): Defines how the status ends.
  - _Timed_: Ends after a set duration expires.
  - _Until Removed_: Persists until removed by a dispel, ability, or rule.
  - _Until Trigger_: Persists until a defined break condition is met. _(Note: If this is selected, `Breaks` must be included in the `features` array, otherwise the status will persist indefinitely)._
  - `duration` (Float): Base duration in seconds. _(Shows if duration_type == Timed)_
- `stack_mode`(Enum: None, Refresh, Stack, Independent): Defines how multiple applications of the same status interact.
  - _None_: New applications are ignored while the status is active.
  - _Refresh_: New applications reset the duration to full.
  - _Stack_: New applications add stacks up to a maximum.
  - _Independent_: Multiple separate instances exist simultaneously.
  - `max_stacks` (Int): Maximum number of stacks. _(Shows if stack_mode == Stack)_
  - `max_instances` (Int): Maximum number of simultaneous independent instances. _(Shows if stack_mode == Independent)_
- `modifiers` (Array[StatModifier Resource]): Array of stat or system modifiers applied while the status is active. Each modifier defines a target stat, an operation (add, multiply, set), and a value.
- `targeting_state`(Enum: Normal, Stealthed, Untargetable, Forced Target): Defines how the combat simulator and player UI handle targeting this unit.
  - _Normal_: Standard targeting rules apply.
  - _Stealthed_: Unit is hidden from enemy AI and player reticles unless detected.
  - _Untargetable_: Unit cannot be targeted by single-target attacks or spells.
  - _Forced Target_: Enemies are forced to target this unit, overriding standard threat logic.
- `dispellable` (Bool): Whether the status can be removed by dispel effects. Dispel abilities and items can target this status in two ways: 1) Broadly, by matching its `tags` (e.g., "dispel 1 `magic` `debuff`"). 2) Specifically, by referencing this status's `id` directly in a dropdown menu (e.g., an Antidote item targeting the `debuff_poison` id).
- `behavior_override`(Enum: None, Flee, Attack Source, Stun, Silence, Charm): Registered behavior type that overrides normal behavior while the status is active.
  - `on_remove_behavior` (Enum): Registered behavior type triggered when the status is removed. Defaults to `Resume Directives`. _(Shows if behavior_override != None)_
- `visibility`(Enum: Visible, Hidden, Debug): Determines whether the status appears in UI panels.
  - _Visible_: Shown in target/party frames.
  - _Hidden_: Not shown in UI but still active in simulation.
  - _Debug_: Only visible in debug overlays.
- `vfx_reference` (Resource): Visual effect, overlay, or decal applied to the unit or environment while the status is active.
- `sfx_reference` (AudioStream): Sound effect played on application, tick, or removal.
- `features`(Array[Enum: Periodic, Shield, Breaks]): Array that controls which optional feature modules are active for this status. Adding a feature to this array reveals the corresponding fields in the Inspector.
  - `periodic_interval` (Float): Time in seconds between each periodic tick. _(Shows if features includes Periodic)_
  - `periodic_action` (Enum: Damage, Heal, Resource Drain, Resource Gain, Apply Status): What happens each tick. _(Shows if features includes Periodic)_
  - `periodic_amount` (Float): Base amount used by the periodic action. _(Shows if action == Damage, Heal, or Resource)_
  - `periodic_scaling` (Enum/Resource): Optional source used for scaling the periodic amount, such as caster stats or weapon damage. _(Shows if action == Damage or Heal)_
    - **Periodic Scaling Sources:** Physical DoTs (e.g., Bleed) scale via weapon damage or STR/DEX. Magical DoTs (e.g., Ignite) scale via INT. Healing-over-Time scales via WIS. See [[Core Stats & Progression]].
- `ignores_armor: true` — Bleed damage bypasses the target's Armor mitigation entirely (an internal wound is not stopped by plate). Bleed is still reduced by flat absorbs/shields (see Damage Calculation Order, step 6) but not by Armor % or Magic Resist %. This is the linchpin of Blood Magic's identity: blood *direct* damage is physical (Armor eats it), while blood *bleed* ignores Armor — two lanes, opposite mitigations, one school.
  - `periodic_resource_type` (Enum: Stamina, Mana): Which resource is drained or gained. _(Shows if action == Resource Drain/Gain)_
  - `periodic_apply_status` (StatusEffect Resource): Reference to the StatusEffect Resource applied each tick. _(Shows if action == Apply Status)_
  - `absorb_amount` (Float): Base amount of damage this shield can absorb before depleting. _(Shows if features includes Shield)_
  - `absorb_categories` (Array[Enum/StringName]): Types or tags of damage this shield can absorb (e.g., Physical, Magic). _(Shows if features includes Shield)_
  - `remove_on_deplete` (Bool): If true, the status is automatically removed when absorb_amount reaches zero. _(Shows if features includes Shield)_
  - `break_on_damage_taken` (Bool): Status is removed when the affected unit takes damage. _(Shows if features includes Breaks)_
  - `break_on_action_taken` (Bool): Status is removed when the affected unit takes any action. _(Shows if features includes Breaks)_
  - `break_on_cast` (Bool): Status is removed when the affected unit starts or completes a cast. _(Shows if features includes Breaks)_
  - `break_on_movement` (Bool): Status is removed when the affected unit moves. _(Shows if features includes Breaks)_
  - `break_on_health_threshold` (Bool): Status is removed when the affected unit's health crosses a threshold. _(Shows if features includes Breaks)_
  - `health_threshold_value` (Float): The health percentage that triggers removal. _(Shows if break_on_health_threshold == true)_
  - `break_on_resource_threshold` (Bool): Status is removed when a resource crosses a threshold. _(Shows if features includes Breaks)_
  - `resource_threshold_value` (Float): The resource percentage that triggers removal. _(Shows if break_on_resource_threshold == true)_
  - `resource_type` (Enum: Stamina, Mana): Which resource to monitor. _(Shows if break_on_resource_threshold == true)_
  - `break_on_source_death` (Bool): Status is removed when the unit that applied it dies. _(Shows if features includes Breaks)_
  - `break_on_area_exit` (Bool): Status is removed when the affected unit leaves a defined area. _(Shows if features includes Breaks)_

---

## Source Tracking (Runtime Data)

_Note: These fields are not authored in the Inspector. They are populated by the combat engine at runtime._

- `source_unit`: Unit that applied the status.
- `source_ability`: Ability, item, trap, or effect that applied the status.
- `source_timestamp`: Time of application, used for sorting and resolution order.

## Registered Behavior Types

Behavior overrides use registered behavior handlers rather than raw function references (Callables). The full behavior type list will grow as active abilities, enemy behaviors, and [[AI Directives]] are designed.

Current examples: `None`, `Flee`, `Attack Source`, `Stun`, `Silence`, `Charm`, `Resume Directives`.

## Callables and Authored Content

Authored status data should avoid opaque Callables. Use structured data fields, registered behavior types, documented behavior components, and explicit conditions/actions. Advanced modding may eventually support custom behavior scripts, but those scripts should implement a known interface rather than relying on arbitrary hidden function pointers.