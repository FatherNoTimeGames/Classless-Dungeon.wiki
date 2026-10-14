[[Home]] > [[RTwP Combat Core]] > [[Buffs List]]

# Buffs List

This page catalogs authored Buff status effects. Buffs are beneficial statuses applied to allies or self.

All buffs follow the data shape in [[Status Effects Schema]]. This page contains authored examples, not the generic schema.

## V1 Prototype Buffs

These are the buff statuses used for the V1 prototype. Values are provisional tuning baselines.

### `buff_fortify`

- `id`: `buff_fortify`
- `display_name`: Fortify
- `description`: Increases Armor Rating temporarily.
- `category`: Buff
- `tags`: `defense`, `armor`
- `duration_type`: Timed
- `duration`: 5.0
- `stack_mode`: Refresh
- `modifiers`:
  - `armor_rating`: +40
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Heavy Armor / Fortify

### `buff_aura_of_warding`

- `id`: `buff_aura_of_warding`
- `display_name`: Aura of Warding
- `description`: Reduces magic damage taken.
- `category`: Buff
- `tags`: `defense`, `magic`, `aura`
- `duration_type`: Until Removed
- `stack_mode`: Refresh
- `modifiers`:
  - `magic_damage_taken`: -5%
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Light Magic / Aura of Warding
- Notes:
  - Design target is self and nearby allies.
  - V1 may implement self-only if party aura plumbing is not ready.
  - This adds resistance to all elemental damage types. For each element, it counts toward that element's 75% total resistance cap.

### `buff_stealthed`

- `id`: `buff_stealthed`
- `display_name`: Stealthed
- `description`: Hides the unit and disables Auto-Attack until Stealth breaks.
- `category`: Buff
- `tags`: `stealth`, `evasion`
- `duration_type`: Until Removed
- `stack_mode`: None
- `targeting_state`: Stealthed
- `dispellable`: true
- `visibility`: Visible
- `source_ability`: Light Armor / Feint
- Notes:
  - Stealth breaking is governed by the global Stealth rules in [[RTwP Combat Core]].
  - Gaining this buff disables Auto-Attack.
  - Removing this buff does not automatically re-enable Auto-Attack.

## Forced Stealth Scope

The revised combat source gives explicit forced-stealth effects a maximum 3-second untargetable window and an earlier provisional 3–5 minute cooldown estimate, now under review against the newer roughly one-minute mission-pacing guideline. This does not replace the authored `Until Removed` duration of `buff_stealthed`. State composition and break interactions remain open in [[RTwP Combat Core]] and [[Status Effects Schema]]; no new forced-stealth status or ability is invented here.

## Future Buffs

Additional buffs will be authored during the full ability, equipment, and enemy passes. Passive abilities that only modify stats permanently do not need to appear here unless they create a runtime status.