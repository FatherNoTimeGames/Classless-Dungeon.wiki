[[Home]] > [[Coding Principles]]

# Coding Principles

This page defines the technical tenets that govern how **Classless Dungeon** is built. These principles prioritize developer sustainability, artist-friendly workflows, and long-term maintainability over premature optimization or industry-standard complexity. All code architecture decisions must serve these goals.

Development and testing follow this strict order. Features must be fully functional and performant on higher-priority platforms before lower-priority ones are considered:

- **Steam Deck / Controller-First:** Primary target. All UI, input, and performance budgets are designed for handheld/controller play first. RTwP pause flow and Directive editing must be seamless with gamepad. Personal APK builds for Bluetooth controller testing on low-end Android devices are permitted for on-the-go validation, but never drive feature design.
- **Desktop PC (KB/M):** Secondary target. Keyboard/mouse support is additive, not foundational. Never design UI assuming mouse precision.
- **Mobile (Touch):** Tertiary target. Touch adaptation is addressed only after PC parity. Must run on low-spec ("potato") hardware. No mobile-exclusive mechanics.
- **Console:** Lowest priority. Deferred until core loop is proven on Steam Deck.

Modular architecture is not a technical luxury—it is a requirement for solo development by an artist-systems designer. Every system must adhere to these rules:

- **Isolated Boundaries:** Systems communicate only through well-defined interfaces. Changing Equipment & Build Synergy must never require touching RTwP Combat Core code.
- **Data-Driven Content:** All gameplay content, including characters, Tactical Directives, items, enemies, skills, abilities, statuses, affix blocks, and universal toggle abilities such as Auto-Attack, lives in external data structures. Code defines behavior; data defines values. You should never edit GDScript to add a new skill or tweak a debuff duration.
- **Single Responsibility:** Each script/node does one thing. As a guideline, scripts should stay under ~300 lines to reduce cognitive load. If a file handles multiple concerns, it must be split. Clarity trumps DRY purity.
- **Safe Iteration:** Systems must fail gracefully. Missing resources or malformed data should log clear errors and use safe defaults—not crash the editor or corrupt saves.

Moddability is a core design pillar, not an afterthought. The same structures that make the game maintainable for you make it extensible for others:

- **No Hardcoded Values:** All tunable parameters, such as GCD duration, threat multipliers, injury thresholds, auto-attack speeds, armor values, block mitigation values, and affix budgets, are exposed in data files or inspector-exported variables.
- **Structured Effects Over Hidden Code:** Status effects, affix blocks, and item behaviors should use enumerated types, registered behaviors, and explicit data fields. Avoid opaque function references where a documented data-driven interface can work instead.
- **Documented Hooks:** Public APIs for extending systems, such as custom Directive conditions, new status effects, or new affix effect types, must include inline comments explaining usage, expected inputs/outputs, and example implementations.
- **Stable Data Schemas:** Resource schemas are versioned. Breaking changes require migration tools or clear deprecation notices.
- **Open Source Readiness:** Code structure assumes eventual public release. Avoid proprietary dependencies.

Your time is better spent designing than debugging. Technical implementation must minimize friction for non-programmers using Godot 4:

- **Inspector-First Authoring:** Use custom `Resource` types for all content, including skills, gear, enemies, Directive presets, status effects, affix blocks, and universal abilities. These provide typed fields, validation, tooltips, and drag-drop assignment directly in Godot’s Inspector. This is the primary content creation workflow.
- **Visual Editors for Complex Data:** Build lightweight EditorPlugins for systems requiring relational or hierarchical editing, such as Directive slot editors, skill dependency graphs, affix block libraries, and status effect builders. Never force raw JSON editing for routine tasks.
- **JSON as Fallback, Not Default:** JSON import/export exists for bulk operations, version control diffs, and modder access—but the Inspector/visual tools are the canonical authoring path.
- **Clear In-Editor Feedback:** Validation errors must appear as Inspector warnings or console messages with plain-language fixes. “Invalid stat reference” is unacceptable; “Skill ‘Fireball’ references nonexistent stat ‘MAGIK’. Valid: STR, INT, AGI, VIT” is required.
- **Hot-Reload Where Possible:** Data changes should reflect in-editor without full restarts. Iteration speed directly impacts design quality.
- **Zero Code for Content Addition:** Adding a new enemy, skill, ability, status, affix block, or gear type should require zero GDScript edits if the underlying system is complete. If code changes are needed, the system is insufficiently data-driven.