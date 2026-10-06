[[Home]] > [[RTwP Combat Core]] > [[Combat Log UI]]

# Combat Log UI

This page defines the player-facing combat log system. The combat log is a core transparency tool for **Classes Dungeon**. It must explain what happened, why it happened, and which system caused it.

Core combat simulation rules live in [[RTwP Combat Core]].

## Purpose

The combat log exists to support:

-   Tactical readability.
-   AI debugging.
-   Build verification.
-   Damage/healing review.
-   Status interaction clarity.
-   Player trust in simulation rules.

Because the player programs party behavior through [[AI Directives]], the log must make cause and effect explicit. If an ally acts, fails to act, interrupts, dies, or removes a status, the player should be able to inspect why.

## Log Entry Structure

Each combat log entry should include enough data to support filtering, sorting, tooltips, and explanation.

Recommended entry fields:

-   **Timestamp:** Combat time or real time.
-   **Message:** Human-readable summary.
-   **Tags:** One or more filter tags.
-   **Source Unit:** Unit that caused the event, where relevant.
-   **Target Unit:** Unit affected by the event, where relevant.
-   **Ability Reference:** Ability, item, status, or effect involved.
-   **Value:** Damage, healing, threat, resource amount, duration, or stack count where relevant.
-   **Directive Reference:** Matched Directive rule, if the action came from [[AI Directives]].
-   **Failure Reason:** Reason an action failed, if applicable.

Not every entry requires every field, but the log system should support them.

## Entry Tags

Every combat log entry should have one or more type tags. Tags make filtering and custom tabs easy.

Expected tag categories:

-   `ability`
-   `damage`
-   `healing`
-   `resource`
-   `status`
-   `interrupt`
-   `revive`
-   `downed`
-   `threat`
-   `directive`
-   `command`
-   `movement`
-   `high_frequency`

Entries may have multiple tags.

Example:

> An interrupt ability could be tagged as both `ability` and `interrupt`.

Example:

> A Directive-triggered heal could be tagged as `ability`, `healing`, and `directive`.

## Default Visible Events

The default combat log should show meaningful discrete events.

Default log-worthy events include:

-   Ability used
-   Ability failed
-   Damage dealt
-   Healing done
-   Resource insufficient
-   Status applied
-   Status removed
-   Status resisted
-   Status dispelled
-   Cast interrupted
-   Unit downed
-   Revive completed
-   Threat forced by taunt
-   Pause command issued
-   Directive action executed

These entries should be readable without being overwhelming.

## High-Frequency Events

High-frequency events may be available as optional filters, but they should be disabled by default.

Examples:

-   GCD started
-   GCD ended
-   Resource regeneration tick
-   Minor threat value changes
-   Periodic status tick damage where not user-relevant
-   Movement path updates
-   Repeated Directive evaluation attempts

These options support debugging and specialized player preferences, but they should not clutter the default experience.

## Filtering

Players should be able to filter log entries using checkboxes for each entry tag.

Filtering requirements:

-   Simple checkbox list.
-   Controller-friendly navigation.
-   Grouped categories where useful.
-   Search field optional but desirable.
-   Select all / deselect all options.
-   Saveable filter presets.

Example filter groups:

```text
Combat:
  ability
  damage
  healing
  interrupt
  downed
  revive

Status:
  status

Resources:
  resource
  high_frequency

AI:
  directive
  command

Movement:
  movement