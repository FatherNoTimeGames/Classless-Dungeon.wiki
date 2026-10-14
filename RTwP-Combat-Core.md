[[Home]] > [[RTwP Combat Core]]

# RTwP Combat Core

This page defines the real-time-with-pause simulation layer. All combat interactions—player, ally, enemy, environmental—are governed by these rules. This system must be stable before [[Classless Characters]], [[Tactical Directives]], [[Equipment & Build Synergy]], and [[Enemy Design & Threat]] can be meaningfully built.

## Subpages

- [[Buffs List]]
- [[Debuffs List]]
- [[Status Effects Schema]]
- [[Combat Log UI]]

## Global Cooldown

The GCD prevents ability spam while enabling fluid combos. It is a soft cooldown applied per-unit after most **activated** actions.

- **Scope:** The GCD governs abilities, consumables, and activated items. It does **not** govern auto-attacks, which run on an independent per-weapon auto-attack timer (see [[Weapon Data Model]]). The two systems are orthogonal: a unit can auto-attack on its weapon timer while simultaneously being on GCD for abilities.
- **Base Duration:** Current baseline 1.2 seconds, tunable. A rounded **1.0-second** replacement is proposed for discussion; it is not yet adopted. Preserve the distinction between GCD duration and an ability's personal cooldown.
- **Exceptions:** Movement, dodges, interrupts, auto-attacks, auto-attack toggles, and abilities tagged `No GCD` do not trigger the GCD.
- **Visibility:** The UI must clearly show remaining GCD for the selected unit and party frames where useful.
- **Pause Interaction:** Pause commands do not bypass the GCD. If a commanded action is legally usable outside the GCD, it may execute immediately. Otherwise, it waits until the unit can legally perform it.
- **Personal Cooldowns:** Most, ideally all, activated combat abilities respect the GCD even when they have their own cooldown. Off-GCD exceptions should be rare and explicitly authored.
- **Overlap vs Sequential Timing — Open:** A personal cooldown can run concurrently with the GCD, or a custom rule could start it after the GCD. With a proposed 1-second GCD and a 2-second personal cooldown, these models make that ability reusable after 2 or 3 seconds respectively. Either model can allow a different ability after the GCD; respecting the GCD does not by itself make all personal timers shared. Resolve this before using recovery duration in XP tuning.

## Telegraphs & Readability

All significant enemy actions and player abilities must communicate intent clearly. Readability trumps realism.

- **AoE Indicators:** High-contrast shapes such as circles, cones, and rectangles.
- **Threat Colors:** Warning states and imminent states should be visually distinct.
- **Occlusion:** Important telegraphs should render clearly even when partially behind terrain.
- **Audio Support:** Telegraphs should include audio cues where helpful.
- **No Hidden Mechanics:** If an action can be reacted to, the player must be given a readable indication of it.
- **Floating Text Feedback (Resists vs Immunities):**
  - *Damage:* Enemies are never 100% immune to damage. If an attack hits a heavy resistance, floating text or the combat log should indicate **"Resisted"** (or show reduced damage numbers). If it hits a vulnerability, it indicates **"Vulnerable"**.
  - *Status/CC:* If a status effect or crowd control ability fails due to a target's complete immunity (or Boss Threshold), floating text must appear above the target (e.g., "Immune: Stun", "Immune: Charm") to provide immediate visual confirmation.
- **Information Gathering:** Enemy resistances and immunities are not revealed on the target frame by default. The **Perception** skill (see [[Skills & Proficiencies]]) reveals per-enemy information during a mission. A **Hub Intel Upgrade** (see [[Hub & Persistence]]) reveals general enemy information about a mission before the expedition begins.

## Cast Bars & Casting States

Cast bars are part of the core combat simulation because they define timing, interrupts, and action locks.

- **Visible Cast Times:** Major spells, heals, channels, and other timed abilities display cast bars.
- **Full Cast Interruptibility:** A cast is interruptible for its full duration unless the cast or caster has an explicit uninterruptible property.
- **Cast Locks:** While casting, a unit may be prevented from taking other actions unless an ability specifically allows it.
- **Failure Feedback:** Failed casts must clearly state why they failed: interrupted, out of range, insufficient resource, on cooldown, disabled by status, etc.

## Positioning & Facing

Positioning matters, but it should not become a universal global damage tax.

- **Melee vs Ranged:** Range matters for attacks, spells, and abilities.
- **Line of Sight:** Ranged attacks and spells require line of sight unless an ability says otherwise.
- **Facing Queries:** The combat system provides facing and position queries for skills that care about them.
- **No Global Positional Bonuses:** There are no automatic global flanking, rear, blind spot, or height bonuses.
- **Skill-Granted Positional Effects:** Positional bonuses exist only when granted by skills, passives, equipment, or status effects.
- **Height Bonus Deferred:** Height-based modifiers are not part of the core MVP and may be revisited later.

Example future behavior:

> A skill may say, "Deal bonus damage when attacking from behind." That is a skill-specific positional rule, not a global combat rule.

## Defensive Rolls

When an incoming attack successfully bypasses a target's Dodge (Avoidance), it is evaluated against secondary mitigation layers in the following strict order: Parry, Block, and finally Armor/Resistance.

- **Dodge (Primary Avoidance):** Governed by **AGI** and **Light Armor proficiency**. If Dodge triggers, the attack is fully avoided. (See [[Stat Math & Derived Values]] for exact formulas and caps).
- **Parry (Secondary Avoidance):** Governed strictly by the target's **equipped Weapon Skill Level**.
  - *Formula:* `Weapon Skill Level × 0.5`. Cap: 25%.
  - *Effect:* If Parry triggers, it **fully mitigates** the incoming damage. Parry itself grants no counter-attack or GCD reset by default. A character may unlock a passive ability (via [[Abilities & Spells]]) that grants a free counter-attack upon a successful Parry. The counter-attack is a **free instant attack** that bypasses both the GCD and the auto-attack timer.
- **Block (Partial Mitigation):** Governed by the base **Block Chance** of an equipped Shield, plus any modifiers from abilities, gear, or passives.
  - *Block Chance Cap:* 30% total Block Chance.
  - *Base Block Mitigation:* 30%.
  - *Shield Support Skill Bonus:* +1% Block Mitigation per Shield skill level, max +20% at skill level 20.
  - *Permanent Soft Cap:* 60% Block Mitigation from permanent sources such as Shield skill, gear affixes, and passives.
  - *Absolute Hard Cap:* 75% Block Mitigation. Temporary long-cooldown abilities may exceed the 60% soft cap, but never the 75% hard cap.
  - *Effect:* If Block triggers, it mitigates incoming damage by the unit's current Block Mitigation value. Block does **not** prevent "On Hit" status application: the weapon still made contact, so On-Hit statuses apply at full strength and duration.
- **Attack Tags:** Attacks and abilities may carry defensive bypass tags that override the rolls above. Tags must be communicated via telegraphs per the readability rules.
  - `Unblockable`: ignores Block (typically telegraphed boss heavy attacks).
  - `Unavoidable`: ignores Dodge, Parry, and Block; resolves directly against mitigation. Ground-targeted AoE effects are inherently Unavoidable.
- **Armor (Physical Mitigation):** Applied after avoidance rolls. Governed by equipped Armor pieces and **Heavy Armor proficiency**.
  - *Formula:* `(Total Armor Rating / 2) + (Heavy Armor Skill Level × 0.5)`. Cap: 75%.
  - *Effect:* Reduces incoming Physical damage (Slash, Pierce, Blunt) by the calculated percentage.
- **Magic Resistance (Magical Mitigation):** Applied against magical damage, including elemental types (Fire, Frost, Lightning, Holy, Nature, Dark) and generic magic effects with no specific element.
  - *Blanket Mitigation:* Governed by **WIS** (`WIS × 1.5`, Cap 40%). Applies to all elemental damage types.
  - *Specific Mitigation:* Specific elemental resistances (e.g., +20% Fire Resist) are not derived from stats. They are granted exclusively by specific gear affixes, passives, or status effects.
  - *Total Element Cap:* The sum of Blanket and Specific resistance for any single element is capped at **75%**.
- **Critical Strikes:** Critical strike chance is governed by the attacker's **LCK** and applies universally. A defender's **Anti-Crit** (granted by armor proficiency) reduces incoming critical strike chance before the damage calculation occurs.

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

The revised source adds a **1–2 second healer threat grace period**, with a visible UI indicator. Duration is provisional tuning.

**Confirmed behavior:** Delay enemy target switches caused by healing. Healing threat accumulates normally during the window: 1.5 threat per point of effective healing, split across engaged enemies, with no threat from overhealing. Grace does not defer threat generation, erase threat, or grant damage immunity.

**Still open:** The exact trigger, refresh behavior, per-enemy scope, and interaction with Sticky Aggro and explicit targeting overrides need specification.

The UI and combat log should identify the grace window and healing-caused target switches that it delays. See [[Combat Log UI]] and [[Enemy Design & Threat]].

## Pause Commands

Pause is a tactical tool for issuing immediate corrections. It is not a free-cast cheat and it does not bypass core combat legality.

When the game is paused, a Command Menu opens automatically. The same pause button cancels or backs out of the menu.

### Command Flow

1. Pause the game.
2. Command Menu appears.
3. Select a party member from a simple scroll list.
4. Select a command from a simple scroll list.
5. Choose target, point, item, or ability if required.
6. Queue the command.
7. Continue issuing commands or unpause.

### Available Commands

- **Move To:** Move to a point, ally, or enemy position.
- **Attack Target:** Attack the selected target. This enables Auto-Attack against that target and covers immediate focus needs during pause. Issuing this command while Stealthed breaks Stealth unless the command or ability is explicitly tagged `stealth_safe`.
- **Cast Ability:** Use a specific ability on self, target, or point as appropriate.
- **Use Item:** Use a consumable or usable item. Items are drawn from the shared party inventory (see [[Classless Characters]]).
- **Hold Position:** Do not move. Other behavior may continue according to Directives unless further ordered.
- **Retreat:** Automatically move a tunable long distance away from enemies using valid navigation.
- **Stop / Cancel Order:** Clear queued pause commands and return the unit to normal [[Tactical Directives]] behavior.

### Command Rules

- Pause commands temporarily override Tactical Directives.
- Commands still obey GCD, cast locks, resources, range, status locks, cooldowns, and ability availability.
- Each unit can queue a maximum of **3 pause commands** for now.
- A queue limit of **1 per unit** should be prototyped later to compare feel.
- After queued commands complete or expire, the unit returns to normal Directive behavior.
- Focus-like targeting during pause is handled by **Attack Target**.
- Persistent focus logic belongs in Tactical Directives.
- Mark-type effects, such as a status that increases damage against a marked target, will be defined during ability design.

## Dual Resource System

The resource system is extensible. Stamina and Mana are the initial built-in resources, but the framework should allow additional resource types later if needed. Full definitions live in [[Resources: Stamina & Mana]].

### Stamina

Stamina represents physical exertion and martial endurance.

- **Baseline Maximum:** 100.
- **Consumed By:** Physical and martial abilities that explicitly cost Stamina.
- **Regeneration:** Regenerates quickly after a short delay; faster than Mana regeneration.
- **No Stat Governance:** No core stat governs Stamina capacity or regeneration. Modifications come only from explicit gear, skills, or status effects where those systems specify it.
- **Equipment Penalties:** Armor or equipment may add Stamina costs or regeneration penalties where explicitly defined by [[Equipment & Build Synergy]].
- **Not a Defense Tax:** Stamina is not consumed by dodge, parry, block, or auto-attack unless an ability explicitly says so.

### Mana

Mana represents magical power and spellcasting reserve.

- **Consumed By:** Spells, magical buffs, magical debuffs, healing magic, and other explicitly mana-cost abilities.
- **Regeneration:** Regenerates more slowly than Stamina. Scales with **WIS**.
- **Maximum Mana:** Scales with **INT**.
- **Modifier Support:** Maximum Mana and regeneration can additionally be modified by gear, skills, or status effects where specified.
- **Restoration:** Mana may be restored by items, skills, or status effects where explicitly defined.

Hybrid abilities that use both Stamina and Mana may exist later, but they belong to ability design rather than this core resource definition.

### Resource Checks

- Abilities declare required resource type and cost.
- If a unit lacks sufficient resource, the action is blocked.
- Resource insufficiency must be clearly communicated through UI, audio, and combat log feedback.

## Hit Resolution

Hit chance should be important, but it should not become the primary gate for all tactical utility. Accuracy is not a static value; it is a measure of a character's mastery with their equipped tools.

- **Accuracy (Attacker):** Derived directly from the attacker's active Skill Level (e.g., Level 15 *Sword* = 15 Accuracy when swinging a sword; Level 15 *Fire Magic* = 15 Accuracy when casting direct Fire spells). See [[Skills & Proficiencies]].
- **Accuracy Modifiers:** Gear, statuses, or abilities may grant flat Accuracy bonuses that add to the Skill Level-derived value.
- **Avoidance (Defender):** The target's Dodge Chance, derived from **AGI** and **Light Armor proficiency**. Protects against both physical attacks and projectile magic. AoE/ground-targeted effects cannot be dodged.
- **Resolution Formula:** Final Hit Chance = 100% + Attacker Accuracy − Defender Dodge Chance.
- **Clamping:** Final hit chance is always clamped between **5% and 95%**. No attack is ever guaranteed to hit, and no attack is ever guaranteed to miss.
- **No Double-RNG:** If an ability explicitly states it applies a status "On Hit", the status is guaranteed to apply as long as the initial hit roll succeeds. There is no secondary proc roll.
- **Magic vs Physical:** Projectile magic uses the same Accuracy-vs-Dodge roll, with Accuracy derived from the magic school skill. AoE magic always hits and is instead mitigated by Magic Resistance (**WIS**). See [[Core Stats & Progression]].

Example:

```text
Attacker Accuracy (Sword Skill Level 15 + 0 modifiers): 15
Target Dodge (AGI + Light Armor): 25%
Final Hit Chance: 100% + 15 - 25 = 90%
```

## Damage Calculation Order

When an attack lands (bypasses Dodge), the engine resolves damage in this strict order:

1. **Raw Damage:** Base weapon or spell damage + stat scaling + ability multipliers. Hybrid damage types use Split Calculation here (see [[Core Stats & Progression]]).
2. **Critical Strike Check:** Attacker's LCK-derived crit chance vs defender's Anti-Crit. On crit, damage is multiplied by the critical multiplier (2.0×).
3. **Parry Check:** If triggered, damage becomes 0 and the attack ends.
4. **Block Check:** If triggered, damage is reduced by the defender's current Block Mitigation value.
5. **Mitigation Check:** Remaining damage is reduced by Armor % (physical types) or Magic Resistance % (elemental types, including specific elemental resistances).
6. **Flat Effects (last):** Shields/absorbs (see [[Status Effects Schema]]) and any future flat damage modifiers apply after all percentage steps, because flat effects are order-sensitive.
7. **Final Damage:** Applied to the target's health pool.

_Note on order:_ Steps 2–5 are purely multiplicative, so their sequence does not change the final number (multiplication is commutative). The documented order exists for combat-log readability and to define where flat effects (step 6) slot in.

## Periodic Effects (DoTs, HoTs, and Shields)

Periodic effects are status effects that repeat over time, such as Burn, Bleed, healing-over-time effects, resource drains, resource gains, and shields. They are not attacks.

- **No Hit Roll:** Periodic ticks do not roll to hit. They cannot be dodged, parried, or blocked. The original application already happened.
- **Damage Tick Mitigation:**
  - Physical damage ticks normally use the target's Armor mitigation.
  - If the status has `ignores_armor = true`, physical damage ticks skip Armor.
  - Elemental damage ticks normally use the target's Magic Resistance for that element.
  - If the status has `ignores_magic_resistance = true`, elemental damage ticks skip Magic Resistance.
  - After percentage mitigation, flat absorbs and shields apply last, following step 6 of the Damage Calculation Order.
- **Critical Strikes:** If the status has `allow_crit = true`, each damage or healing tick can crit. Ticks use the source unit's Critical Strike Chance against the target's Anti-Crit. The critical multiplier is 2.0×.
- **Threat:** Damage ticks generate threat normally: 1 damage = 1 threat. Healing ticks generate healing threat only for effective healing. Overhealing generates no threat.
- **Resource Ticks:** Resource drain and resource gain ticks do not use mitigation or crit by default. They are utility effects, not damage or healing. If a future effect needs to crit or mitigate, it must be explicitly authored as an exception.
- **Status Application Ticks:** If a periodic tick applies another status, that application is guaranteed subject to immunities and thresholds. There is no secondary proc roll.
- **Shields/Absorbs:** Shield statuses reduce incoming damage after percentage mitigation. They deplete according to their authored absorb amount and categories.

## Auto-Attack

Every unit has a default **Auto-Attack** using their equipped weapon, or the Unarmed/Fists skill if unarmed.

- **Universal Toggleable Ability:** Auto-Attack is a universal ability. It can be assigned to the hotbar like any other ability.
- **Toggle Behavior:** Right-clicking an enemy with mouse, or using the controller engage input, toggles Auto-Attack on against that target. Disengaging, losing range, or gaining Stealthed toggles Auto-Attack off.
- **Cost:** 0 Stamina, 0 Mana.
- **GCD:** Auto-attacks do **not** trigger or respect the GCD. They run on the weapon's independent auto-attack timer.
- **Damage:** 100% of the equipped weapon's base damage range, scaled by that weapon's authored 70/30 stat profile. Formula: `base_damage × (0.7 × primary_stat/10 + 0.3 × secondary_stat/10)`. (Provisional; see [[Weapon Data Model]].)
- **Status Effects:** Auto-attacks deal the weapon's authored damage type(s) but do **not** apply status effects. Status effects come exclusively from abilities, consumables, and explicit effects. A weapon may deal Fire damage on auto-attack without applying Burn; Burn comes from a Fire Magic ability.
- **Movement:** Movement does **not** cancel or pause the auto-attack timer while Auto-Attack is enabled.
- **Skill XP:** A qualifying auto-attack awards an interval-normalized per-action XP budget distributed by equipped hands, including Unarmed/Fists. An executed attack that misses through hit/evasion resolution still earns XP; a failed, cancelled, or ineffective action does not. See [[Skills & Proficiencies]] for eligibility and hand-share allocation. The old encounter-wide contribution threshold no longer gates these awards.
- **Stealth Interaction:** Any Auto-Attack that deals damage breaks Stealthed. Gaining Stealthed disables Auto-Attack. Auto-Attack remains disabled while the unit is Stealthed. Removing Stealthed does not automatically re-enable Auto-Attack.

## Stealth

Stealth is a targeting state, not simply a visual effect. It is governed by the `Stealthed` value in `targeting_state` on [[Status Effects Schema]].

- **Stealth Sources:**
  - **Non-combat regular stealth:** Every character has, or will have, a baseline regular stealth ability for out-of-combat use. It is disabled once combat begins and does not grant combat Stealthed. The exact ability entry is deferred to the ability design pass.
  - **Combat stealth:** Granted only by explicit abilities, effects, or equipment. Combat stealth applies the `Stealthed` targeting state for its authored duration.
- **Stealthed State:** A Stealthed unit is hidden from enemy AI and normal player reticles unless detected, and is not a valid target for normal combat targeting while Stealthed.
- **Threat Preservation:** Combat stealth does not clear threat. The Stealthed unit remains in enemy threat tables, but cannot be selected as a valid target while Stealthed. When Stealth ends, or if an explicit effect detects or reveals the unit, normal threat targeting resumes.
- **Auto-Attack Suppression:** Gaining Stealthed disables Auto-Attack. Auto-Attack cannot fire while Stealthed.
- **Damage-over-Time Attribution:** Periodic damage already applied by the unit before it became Stealthed does not break Stealth when it ticks. Those ticks still count as damage dealt by the original source for threat generation and any damage tracking. Damage tracking systems may exist later, but the engine must preserve source attribution.
- **Breaking Stealth:** Stealthed is removed when the Stealthed unit:
  - Takes damage from any source, including periodic damage ticks.
  - Performs an attack that deals damage, including an auto-attack, counter-attack, or ability attack.
  - Uses an ability or item that is not explicitly tagged `stealth_safe`.
  - Performs any other action designated as hostile or stealth-breaking.
- **Stealth-Safe Actions:** Abilities, items, or commands may carry the `stealth_safe` tag. A `stealth_safe` action does not break Stealth by itself unless it also deals damage or is otherwise designated as stealth-breaking.
- **Movement:** Ordinary movement does not break Stealth by default. This is a provisional prototype rule and may be tuned later. Movement abilities or forced-motion effects may break Stealth if explicitly authored.
- **Re-Enablement:** Removing Stealthed does not automatically re-enable Auto-Attack. The player must re-engage the target or toggle Auto-Attack back on.

### Forced Stealth Limits

Explicit forced-stealth effects have the following limits in the revised source:

- **Untargetable window:** A maximum of **3 seconds**.
- **Cooldown:** Earlier **3–5 minute** estimate remains provisional and is **under review** against the newer mission-pacing preference for cooldowns generally no longer than roughly 1 minute. No replacement value is chosen; do not treat the multi-minute estimate as a finalized exception.
- **Purpose:** Repositioning or enabling follow-up abilities.
- **Threat:** Stealth retains existing threat; forced stealth does not create a threat reset.

These limits describe the forced-stealth effect, rather than making every regular Stealthed status a 3-second effect. The current `buff_stealthed` status remains governed by its authored duration and the ordinary global break rules.

**Open interaction:** Specify how the forced effect combines the schema's separate `Stealthed` and `Untargetable` targeting states, whether damage and hostile actions end its untargetable window, and how detection/reveal affects it. Untargetability is not itself a definition of damage immunity. Do not infer that forced stealth prevents existing periodic damage or extends ordinary stealth indefinitely. See [[Status Effects Schema]] and [[Buffs List]].
