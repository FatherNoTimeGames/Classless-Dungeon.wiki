[[Home]] > [[Equipment & Build Synergy]] > [[Weapon Data Model]]

# Weapon Data Model

This page defines the authored properties of every weapon item. Weapons are the primary source of auto-attack damage and the vehicle for physical damage type expression. All values below are **provisional starting points** for prototype tuning and live in `TuningConfig` per [[Stat Math & Derived Values]].

## Authored Properties (Per Item)

Every weapon item carries the following authored fields:

- **Weapon Type:** Determines which Weapon Skill levels on use (e.g., Sword, Dagger, Bow). See [[Skill List]].
- **Use Case:** 1-Handed or 2-Handed. Determines which Support Skills level concurrently.
- **Base Damage Range:** The raw damage window before stat scaling (e.g., 10–15). Authored per item. Starting points below.
- **Damage Type Split:** The percentage breakdown of physical and/or elemental damage types (e.g., 70% Slash / 30% Pierce). Resolved via Split Calculation (see [[Core Stats & Progression]]). A weapon may deal elemental damage types (e.g., a Fire-damage dagger deals Fire, not Slash/Pierce), but auto-attacks never apply status effects.
- **Stat Scaling Profile:** A 70/30 split determining which stats drive damage. Defaults to the weapon type's canonical split (see [[Skill List]]), but individual items may deviate (e.g., a "Dex Rapier" swaps to 70 DEX / 30 STR). Every weapon always uses 70/30; only which stats occupy the 70 and 30 slots may vary.
- **Auto-Attack Speed:** Seconds per swing on the independent auto-attack timer. Does not interact with the GCD. Authored per item; defaults below.

**Set exclusion:** Weapons carry **no Set Family Tag**. Sets are an armor-only phenomenon (see [[Affixes & Modularity]] → Set Bonuses via Base Families); a weapon's full identity lives in its base shell + blocks.

## Damage Formula (Auto-Attack)

```text
auto_attack_damage = base_damage × (0.7 × primary_stat/10 + 0.3 × secondary_stat/10)
```

- `base_damage` is the midpoint of the item's authored range.
- `primary_stat` and `secondary_stat` are the item's Effective stat values (Inherent + gear + buffs), per the Inherent vs. Effective split.
- The 0.7 / 0.3 weights are fixed. Only which stats they point to varies per item.
- Abilities multiply or modify this result (e.g., Strong Strike applies a 1.2× multiplier to the next auto-attack).

**Normalization note:** Auto-attack speeds are tuned so that DPS (damage per second) is roughly comparable across weapon types at the auto-attack layer. Weapon identity lives in rhythm, proc frequency, crit opportunity, damage type, and ability synergy — not in raw auto-attack DPS gaps.

## Default Auto-Attack Speeds (Provisional)

| Weapon | Speed (s/swing) | Feel |
|---|---|---|
| Dagger | 0.8 | Rapid pokes |
| Unarmed | 0.9 | Flurry of fists |
| Wand | 1.0 | Quick zap |
| Whip | 1.2 | Fast lash, mid-range |
| Throwing | 1.2 | Quick toss |
| Sword | 1.4 | Steady rhythm |
| Bow | 1.5 | Draw-and-release |
| Club | 1.6 | Heavy, deliberate |
| Axe | 1.6 | Heavy, deliberate |
| Polearm/Spear | 1.6 | Measured thrust |
| Staff | 1.8 | Wide, sweeping |
| Crossbow | 2.0 | Mechanical wind-up |
| Greatsword (2H) | 2.4 | Slow, devastating |

Individual items may deviate (e.g., a "Swift Rapier" at 0.7s, a "Colossal Maul" at 2.8s).

## Default Base Damage Ranges (Provisional)

| Weapon | Base Range | Notes |
|---|---|---|
| Dagger | 6–10 | Fast, low per-hit |
| Unarmed | 5–9 | Baseline filler |
| Wand | 6–10 | Caster filler; intentionally low DPS |
| Whip | 8–13 | Mid-range; ~25% damage penalty applied separately |
| Throwing | 8–13 | ~25% damage penalty applied separately |
| Sword | 10–15 | Versatile middle ground |
| Bow | 12–18 | Sustained ranged |
| Club | 12–18 | Heavy blunt |
| Axe | 13–19 | Heavy slash/blunt |
| Polearm/Spear | 12–18 | Reach |
| Staff | 10–16 | Melee magic; spells do the real damage |
| Crossbow | 18–26 | Burst ranged; slow |
| Greatsword (2H) | 18–26 | Slow, big per-hit; 2H skill adds 10–15% on top |

## Auto-Attack Rules

- Auto-Attack is a universal toggleable ability. It can be assigned to the hotbar.
- Right-clicking an enemy with mouse, or using the controller engage input, toggles Auto-Attack on against that target.
- Auto-attacks fire on the weapon's independent timer. They do **not** trigger or respect the GCD.
- Movement does **not** cancel or pause the auto-attack timer while Auto-Attack is enabled.
- Auto-attacks **break** Stealthed targeting state when they deal damage.
- Gaining Stealthed disables Auto-Attack. Auto-Attack remains disabled while Stealthed. Removing Stealthed does not automatically re-enable Auto-Attack.
- Auto-attacks deal the weapon's authored damage type(s) but do **not** apply status effects. Status effects come exclusively from abilities, consumables, and explicit effects.
- Auto-attacks cost 0 Stamina and 0 Mana.
- Auto-attacks count as use of the equipped weapon skill or Unarmed/Fists for the [[Skills & Proficiencies]] Skill XP Pool, provided the Meaningful Contribution Threshold is met.

## 2-Handed Interaction

The 2-Handed Support Skill grants a **10–15% damage bonus** on top of the weapon's normalized base damage. This is a modest per-swing increase; the greatsword's primary identity is its slow auto-attack speed and big base damage range, not a large multiplier. The 2H bonus stacks with ability multipliers (e.g., Strong Strike's 1.2×).

## Spell Damage Scaling (Boundary Note)

Spells do not use a weapon item for damage scaling. Spell damage is authored per ability/spell, scaling off the caster's Effective stats according to the spell's own profile. The magic school's Growth Split feeds `accumulated_skill_bonus` only. This page governs **weapon items** exclusively.