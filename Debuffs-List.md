[[Home]] > [[RTwP Combat Core]] > [[Debuffs List]]

# Debuffs List

This page catalogs authored Debuff status effects. Debuffs are harmful statuses applied to enemies.

This page also holds Neutral statuses that primarily affect enemies or create tactical targets, such as `neutral_marked`. Pure beneficial buffs live in [[Buffs List]].

All debuffs follow the data shape in [[Status Effects Schema]]. This page contains authored examples, not the generic schema.

## V1 Prototype Debuffs

These are the debuff statuses used for the V1 prototype. Values are provisional tuning baselines.

### `debuff_bleed`

- `id`: `debuff_bleed`
- `display_name`: Bleed
- `description`: Physical damage over time that ignores Armor.
- `category`: Debuff
- `tags`: `dot`, `physical`, `bleed`
- `duration_type`: Timed
- `duration`: 6.0
- `stack_mode`: Refresh
- `features`: Periodic
- `periodic_interval`: 1.0
- `periodic_action`: Damage
- `periodic_amount`: 0.10
- `periodic_scaling`: weapon_damage
- `periodic_mitigation_class`: Physical
- `periodic_damage_tags`: `bleed`, `physical`
- `ignores_armor`: true
- `allow_crit`: true
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Sword / Severing Arc
- Notes:
  - Bleed represents an internal wound. It bypasses Armor, but it can still be reduced by flat absorbs or shields.
  - Bleed damage ticks generate threat normally: 1 damage = 1 threat.
  - Stacking Bleed is deferred; V1 uses Refresh for simplicity.

### `debuff_burn`

- `id`: `debuff_burn`
- `display_name`: Burn
- `description`: Fire damage over time.
- `category`: Debuff
- `tags`: `dot`, `magic`, `fire`, `burn`
- `duration_type`: Timed
- `duration`: 4.0
- `stack_mode`: Refresh
- `features`: Periodic
- `periodic_interval`: 1.0
- `periodic_action`: Damage
- `periodic_amount`: 0.50
- `periodic_scaling`: INT
- `periodic_mitigation_class`: Elemental
- `periodic_element`: fire
- `periodic_damage_tags`: `burn`, `fire`, `magic`
- `ignores_magic_resistance`: false
- `allow_crit`: true
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Fire Magic / Fireball
- Notes:
  - Burn is mitigated by Fire Resistance and the target's blanket Magic Resistance, subject to the total element cap.
  - Burn damage ticks generate threat normally: 1 damage = 1 threat.

### `debuff_slow`

- `id`: `debuff_slow`
- `display_name`: Slow
- `description`: Reduces movement speed.
- `category`: Debuff
- `tags`: `control`, `movement`
- `duration_type`: Timed
- `duration`: 3.0
- `stack_mode`: Refresh
- `modifiers`:
  - `movement_speed`: multiply 0.80
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Heavy Armor / Bellow

### `debuff_stun`

- `id`: `debuff_stun`
- `display_name`: Stun
- `description`: Prevents actions temporarily.
- `category`: Debuff
- `tags`: `control`, `stun`
- `duration_type`: Timed
- `duration`: 2.0
- `stack_mode`: None
- `behavior_override`: Stun
- `on_remove_behavior`: Resume Directives
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Shield / Shield Charge
- Notes:
  - Stun is subject to CC thresholds and immunities where authored by enemies or bosses.

## Neutral Status Placeholders

### `neutral_marked`

- `id`: `neutral_marked`
- `display_name`: Marked
- `description`: Marked by a scout. Takes increased damage from the caster.
- `category`: Neutral
- `tags`: `marked`
- `duration_type`: Timed
- `duration`: 10.0
- `stack_mode`: Refresh
- `modifiers`:
  - `damage_taken_from_source`: +10%
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Perception / Mark Target
- Notes:
  - This is a source-specific modifier. The engine must track `source_unit` at runtime.

## Future Debuffs

Additional debuffs will be authored during the full ability, equipment, and enemy passes.