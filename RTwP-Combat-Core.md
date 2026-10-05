[[Home]] > [[Core Pillars]] > [[RTwP Combat Core]]

# RTwP Combat Core

This page defines the real-time-with-pause simulation layer. All combat interactions—player, ally, enemy, environmental—are governed by these rules. This system must be fully functional before [[Classless Characters]], [[AI Directives]], or [[Equipment & Build Synergy]] can be meaningfully prototyped.

## Global Cooldown (GCD)
The GCD prevents ability spam while enabling fluid combos. It is a *soft* cooldown applied per-unit after most actions.
-   **Base Duration:** 1.2 seconds (tunable via `combat_globals.gd` Resource).
-   **Exceptions:** Dodges, interrupts, and movement do not trigger GCD. Some abilities may have “No GCD” tag.
-   **Visual Feedback:** Subtle radial sweep on unit portrait + controller haptic pulse on activation.
-   **Data Structure:** `GCDController` node attached to every combatant. Exposes `time_remaining`, `is_active`, and `override()` for pause commands.

## Telegraphs & Positioning
All significant enemy actions and player abilities must communicate intent clearly. Readability trumps realism.
-   **AoE Indicators:** High-contrast shapes (circle, cone, rect) with color-coded threat levels (yellow = warning, red = imminent). Must render above terrain occlusion.
-   **Cast Bars:** Visible for all channeled/charged abilities. Interruptible window marked distinctly.
-   **Positional Bonuses:** Flanking (+15% damage), rear (+25%), elevated (+10%). Calculated via dot-product + height delta. No hidden modifiers.
-   **Line of Sight:** Required for ranged attacks/spells. Blocked by geometry, not allies. Visual raycast debug toggle available in-editor.

## Pause Commands
Pause is a *tactical tool*, not a crutch. Commands issued during pause override active [[AI Directives]] temporarily.
-   **Command Types:** Move To, Attack Target, Cast Ability, Use Item, Hold Position, Revive Ally.
-   **Override Duration:** Until command completes or is manually cancelled. AI resumes Directive evaluation afterward.
-   **Queue Limit:** Max 3 queued commands per unit to prevent macro abuse.
-   **Input:** Radial menu (gamepad) / hotkeys (KB/M). Must be accessible within 0.3s of pause trigger.

## Dual Resource System
Every unit manages two independent pools. Classless builds mix these freely.
-   **Stamina:** Physical actions, dodges, parries, heavy armor penalties. Regenerates quickly when inactive (2s delay → 15%/sec). Blocked by exhaustion debuff.
-   **Mana:** Spells, buffs, heals, rituals. Regenerates slowly (1%/sec base) or via items/skills. Not blocked by exhaustion.
-   **Resource Gates:** Abilities declare required resource type + cost. Insufficient resources = greyed-out UI + audio cue. No partial casts.
-   **Data Structure:** `ResourcePool` Resource with `type`, `max`, `regen_rate`, `regen_delay`. Attached to unit as child node.

## Buffs, Debuffs & Status Effects
Statuses are runtime state modifiers defined as data, not code. They are central to [[AI Directives]] condition checking and [[Equipment & Build Synergy]] modifiers.
-   **Unified StatusEffect Resource:** All statuses (Haste, Fear, Poison, Stun, Taunt) share one schema:
    -   `id`: StringName
    -   `duration`: float
    -   `stack_type`: NONE / REFRESH / STACK / INDEPENDENT
    -   `modifiers`: Array of StatModifier Resources
    -   `tags`: Array[String] (e.g., "movement_lock", "interruptible", "magic")
    -   `on_apply` / `on_remove`: Callable hooks (optional)
-   **Priority System:** Higher-priority statuses override lower ones (e.g., Stun > Slow). Priority defined in `status_priority.tres`.
-   **Directive Integration:** Conditions like `Self Has Status Tag [movement_lock]` query this system directly. Enemy and player units use identical logic.
-   **Visual Feedback:** Icon row above unit head. Tooltip shows remaining duration + source. Color-coded by category (green=buff, red=debuff, purple=control).

## Interrupt Mechanics
Interrupts are a core tactical interaction. Success depends on timing, not RNG.
-   **Interrupt Window:** Defined per ability in its cast bar data. Visually marked as white segment on cast bar.
-   **Interrupt Sources:** Specific abilities tagged `interrupt:true`. Not all attacks interrupt.
-   **Success Guarantee:** If input lands within window, interrupt occurs. No dodge/parry roll. Audio + VFX confirmation.
-   **Failure Feedback:** Clear “Too Early/Late” indicator if mistimed. No silent failures.

## Implementation Scaffolding Notes
*(Aligned with [[Coding Principles]])*
-   All tunable values (GCD, regen rates, positional bonuses) live in `CombatGlobals` Resource. Editable in Inspector.
-   `StatusEffect` and `ResourcePool` are custom Resources. New statuses/pools created via right-click > Create New in FileSystem dock.
-   Combat state exposed via signals (`status_applied`, `resource_changed`, `gcd_started`) for UI/Directive consumption. No polling.
-   Debug overlay toggles: GCD timers, LOS rays, positional bonus zones, status stack traces. Essential for solo testing.
-   Unit-agnostic design: Player, ally, and enemy nodes inherit same `CombatantBase` class. No special-case code.