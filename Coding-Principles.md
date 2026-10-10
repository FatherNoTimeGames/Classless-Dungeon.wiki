[[Home]] > [[Coding Principles]]

# Coding Principles

This page defines the technical tenets that govern how **Classless Dungeon** is built. These principles prioritize developer sustainability, artist-friendly workflows, and long-term maintainability over premature optimization or industry-standard complexity. All code architecture decisions must serve these goals.

## Platform Priority Hierarchy
Development and testing follow this strict order. Features must be fully functional and performant on higher-priority platforms before lower-priority ones are considered:
1.  **Steam Deck / Controller-First:** Primary target. All UI, input, and performance budgets are designed for handheld/controller play first. RTwP pause flow and Directive editing must be seamless with gamepad. Personal APK builds for Bluetooth controller testing on low-end Android devices are permitted for on-the-go validation, but never drive feature design.
2.  **Desktop PC (KB/M):** Secondary target. Keyboard/mouse support is additive, not foundational. Never design UI assuming mouse precision.
3.  **Mobile (Touch):** Tertiary target. Touch adaptation is addressed only after PC parity. Must run on low-spec ("potato") hardware. No mobile-exclusive mechanics.
4.  **Console:** Lowest priority. Deferred until core loop is proven on Steam Deck.

## Modularity as Developer Accessibility
Modular architecture is not a technical luxury—it is a requirement for solo development by an artist-systems designer. Every system must adhere to these rules:
-   **Isolated Boundaries:** Systems communicate only through well-defined interfaces. Changing [[Equipment & Build Synergy|gear modifiers]] must never require touching [[RTwP Combat Core|combat state]] code.
-   **Data-Driven Content:** All gameplay content ([[Classless Characters|stats]], [[AI Directives|Directive rules]], items, enemies) lives in external data structures. Code defines *behavior*; data defines *values*. You should never edit GDScript to add a new skill or tweak a debuff duration.
-   **Single Responsibility:** Each script/node does one thing. As a guideline, scripts should stay under ~300 lines to reduce cognitive load. If a file handles multiple concerns, it must be split. Clarity trumps DRY purity.
-   **Safe Iteration:** Systems must fail gracefully. Missing resources or malformed data should log clear errors and use safe defaults—not crash the editor or corrupt saves.

## Modder-Friendly Architecture
Moddability is a core design pillar, not an afterthought. The same structures that make the game maintainable for you make it extensible for others:
-   **No Hardcoded Values:** All tunable parameters (GCD duration, threat multipliers, injury thresholds) are exposed in data files or inspector-exported variables.
-   **Documented Hooks:** Public APIs for extending systems (e.g., custom Directive conditions, new status effects) must include inline comments explaining usage, expected inputs/outputs, and example implementations.
-   **Stable Data Schemas:** Resource schemas are versioned. Breaking changes require migration tools or clear deprecation notices.
-   **Open Source Readiness:** Code structure assumes eventual public release. Avoid proprietary dependencies.

## Artist-First Tooling
Your time is better spent designing than debugging. Technical implementation must minimize friction for non-programmers using Godot 4:
-   **Inspector-First Authoring:** Use custom `Resource` types for all content (skills, gear, enemies, Directive presets). These provide typed fields, validation, tooltips, and drag-drop assignment directly in Godot’s Inspector. This is the *primary* content creation workflow.
-   **Visual Editors for Complex Data:** Build lightweight EditorPlugins for systems requiring relational or hierarchical editing (e.g., Directive slot editor with condition/action pickers, skill dependency graphs). Never force raw JSON editing for routine tasks.
-   **JSON as Fallback, Not Default:** JSON import/export exists for bulk operations, version control diffs, and modder access—but the Inspector/visual tools are the canonical authoring path.
-   **Clear In-Editor Feedback:** Validation errors must appear as Inspector warnings or console messages with plain-language fixes. “Invalid stat reference” is unacceptable; “Skill ‘Fireball’ references nonexistent stat ‘MAGIK’. Valid: STR, INT, AGI, VIT” is required.
-   **Hot-Reload Where Possible:** Data changes should reflect in-editor without full restarts. Iteration speed directly impacts design quality.
-   **Zero Code for Content Addition:** Adding a new enemy, skill, or gear type should require zero GDScript edits if the underlying system is complete. If code changes are needed, the system is insufficiently data-driven.