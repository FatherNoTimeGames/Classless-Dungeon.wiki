[[Home]] > [[Tactical Directives]]

# Tactical Directives

Tactical Directives are player-programmed behavior rules for party members. This is the system previously referred to as AI Directives. Its purpose is to execute the player's strategy predictably and explainably.

## Established Rules

- Each character has **10 active directive slots**.
- The slot limit creates choices about which situations to automate and which to handle through pause commands.
- The 10-slot hotbar is a separate quick-access interface. Every known ability remains available through the pause Command Menu.
- Pause commands temporarily override Directives, obey normal combat legality, and return the unit to normal Directive behavior after completion or expiry.
- Characters' roles emerge from equipment, skills, abilities, and programmed behavior rather than class labels.
- Legal, correctly authored rules must execute reliably. Combat logs explain which rule matched and why an action succeeded or failed.

See [[Classless Characters]], [[RTwP Combat Core]], and [[Combat Log UI]].

## Authoring and Modularity

Directive presets and conditions/actions are data-driven content authored through Godot Resources and an eventual lightweight visual editor. Behaviors use documented interfaces and registered structured handlers, consistent with [[Coding Principles]].

## Prototype Scope

**V1 has no Tactical Directives.** The party is manually controlled. Autonomous Directives enter in V2, with tactical overrides through pause commands. See [[Prototypes]].

## Open Design Work

The export establishes the philosophy, slot limit, and pause override. Evaluation priority, scheduling, condition/action schemas, target selection, retry rules, conflict handling, and the editing UI are not yet specified. Do not infer those rules from the existence of ten slots.
