[[Home]] > [[Threat & Targeting]]

# Threat & Targeting

This page owns threat generation, target selection, Sticky Aggro, healing grace, and leashing.

## Threat & Aggro

Threat is the combat system's targeting pressure layer. It is exposed to [[Tactical Directives]] and enemy behavior.

- **Threat Tables:** Each enemy maintains a threat table of valid hostile units.
- **Baseline Threat Generation:** 1 point of damage dealt generates 1 point of threat on the target hit. 1 point of **effective** healing generates **1.5 points of threat**, split evenly across all enemies currently in combat. Overhealing generates no threat. This makes healers naturally attractive targets in single-target fights (the tank must work to hold aggro) while remaining manageable in multi-target packs.
- **Threat Generation (Other):** Taunts and explicit effects generate or modify threat. Tank-oriented abilities may carry threat multipliers or flat threat additions; these belong to ability design ([[Abilities & Spells]]).
- **Default Targeting:** By default, an enemy targets the highest valid threat unless overridden by statuses, abilities, or behavior effects.
- **Taunt Effects:** Taunt effects can force target, add threat, or set threat to a defined value.
- **Threat Reduction:** Threat reduction, threat transfer, and threat decay are possible through abilities, gear, or status effects where explicitly defined.
- **Inspectable Values:** Threat values must be inspectable in debug and usable by Directive conditions.
- **No Class Assumptions:** Threat behavior emerges from builds, abilities, gear, and Directives—not from class labels.
- **Stealth and Threat:** Combat-forced Stealth does not clear threat. A Stealthed unit remains in threat tables but is not a valid target while Stealthed. Non-combat regular stealth does not alter threat.

### Healer Threat Grace

Use a **1–2 second healer threat grace period**, with a visible UI indicator. Duration is provisional tuning.

**Confirmed behavior:** Delay enemy target switches caused by healing. Healing threat accumulates normally during the window: 1.5 threat per point of effective healing, split across engaged enemies, with no threat from overhealing. Grace does not defer threat generation, erase threat, or grant damage immunity.

**Still open:** The exact trigger, refresh behavior, per-enemy scope, and interaction with Sticky Aggro and explicit targeting overrides need specification.

The UI and combat log should identify the grace window and healing-caused target switches that it delays. See [[Combat Feedback]] and [[Enemy Overview]].

## Threat & Aggro (Enemy Side)

Players generate Threat per [[Combat Overview]]. This section defines how enemies read it.

- **No decay:** Threat does not decay during combat. It clears on leash or death.
- **Sticky Aggro (locked):** An enemy does not switch targets unless a new target exceeds the current target's Threat by **10% (melee range)** or **30% (outside melee range)**. This prevents ping-pong targeting and makes positioning meaningful.
- **Taunt override:** A successful Taunt bypasses Sticky Aggro, setting the taunter's Threat to current highest +1 (or forcing target per the taunt's authored behavior).
- **Stealth interaction:** A Stealthed unit remains in the table but is not a valid target (see [[Stealth]]). The enemy retargets to the next valid highest Threat and moves toward last known positions. Threat is not cleared.
- **Forced Target:** Enemy abilities or statuses may apply `Forced Target`, overriding the table per [[Status Effects Schema]].
- **Multi-enemy:** Each enemy resolves its own table independently. Packs do not share aggro.

### Healing Grace Interaction

The **1–2 second healer threat grace period** delays enemy target switches caused by healing while healing threat accumulates normally. Show a visible UI indicator. Exact trigger/refresh behavior and interaction with Sticky Aggro remain open in [[Combat Overview]]. Grace does not erase threat or cause ordinary threat to decay.

### Leashing

If an enemy is pulled beyond its authored leash radius:

- It becomes Untargetable and immune to damage.
- Its Threat table clears.
- Its Health regenerates to full rapidly.
- It returns to its spawn point and resumes idle behavior.

Leashing prevents exploit-pulling and keeps zone pacing intact.
