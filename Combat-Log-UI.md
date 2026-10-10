[[Home]] > [[RTwP Combat Core]] > [[Combat Log UI]]

# Combat Log UI

This page defines the player-facing combat log system. The combat log is a core transparency tool for **Classless Dungeon**. It must explain what happened, why it happened, and which system caused it.

Core combat simulation rules live in [[RTwP Combat Core]].

## Purpose

The combat log exists to support tactical readability, AI debugging, build verification, damage/healing review, status interaction clarity, and player trust in simulation rules. Because the player programs party behavior through [[AI Directives]], the log must make cause and effect explicit.

## Log Entry Structure

Each combat log entry should include enough data to support filtering, sorting, tooltips, and explanation.

Recommended entry fields:
*   **Timestamp:** Combat time or real time.
*   **Message:** Human-readable summary.
*   **Tags:** One or more filter tags.
*   **Source Unit / Target Unit:** Units involved.
*   **Ability Reference:** Ability, item, status, or effect involved.
*   **Value:** Damage, healing, threat, resource amount, duration, or stack count.
*   **Resolution Type:** Explicitly states if the event was a **Guaranteed Utility** (e.g., Guaranteed Interrupt, Guaranteed Heal) or a **Rolled Avoidance** (e.g., Dodged, Resisted, Parried). This prevents player confusion regarding hit chance vs. guaranteed mechanics.
*   **Directive Reference:** Matched Directive rule, if the action came from [[AI Directives]].
*   **Failure Reason:** Reason an action failed, if applicable.

## Entry Tags

Every combat log entry should have one or more type tags to make filtering easy.
*   `ability`, `damage`, `healing`, `resource`, `status`, `interrupt`, `revive`, `downed`, `threat`, `directive`, `command`, `movement`, `high_frequency`.

Entries may have multiple tags (e.g., an interrupt ability is both `ability` and `interrupt`).

## Default Visible Events

Default log-worthy events include:
*   Ability used / Ability failed
*   Damage dealt / Healing done
*   Resource insufficient
*   Status applied / removed / resisted / dispelled
*   Cast interrupted
*   Unit downed / Revive completed
*   Threat forced by taunt
*   Pause command issued
*   Directive action executed

## High-Frequency Events

Available as optional filters, disabled by default:
*   GCD started/ended
*   Resource regeneration tick
*   Minor threat value changes
*   Periodic status tick damage (where not user-relevant)
*   Movement path updates
*   Repeated Directive evaluation attempts

## Filtering

Players should be able to filter log entries using checkboxes for each entry tag.
*   Simple checkbox list, controller-friendly navigation.
*   Grouped categories (Combat, Status, Resources, AI, Movement).
*   Select all / deselect all options.
*   Saveable filter presets.

## Tabs and Windows

Players should be able to create multiple combat log views.
*   Multiple tabs and multiple detachable windows.
*   Each tab/window can have its own filter set.
*   Windows should be movable and separatable where feasible.
*   Players may maintain several logs at once (e.g., one for damage, one for AI directives, one for verbose debugging).

## Directive Explanations

When an ally acts because of [[AI Directives]], the combat log must explain why.

Example success:
```text
Ally A interrupted Enemy B. (Guaranteed Utility)
Directive Rule #3 matched: Enemy Casting.

Example failure:
Ally C failed to cast Heal.
Reason: Insufficient Mana.
Directive Rule #2 matched: Ally Health < 40%.