[[Home]] > [[Enemy Design & Threat]]

# Enemy Design & Threat

**Status: STRUCTURE LOCKED.** All generated values, multipliers, thresholds, and CC weights below are provisional tuning candidates under the [[Stat Math & Derived Values]] → Tuning Protocol.

This page defines how enemies are authored, how their stats are generated, and how they read and act on player Threat. It is the enemy-side counterpart to [[RTwP Combat Core]].

## Design Goals

- **Symmetrical feel, not symmetrical formulas.** Enemies live in the same numerical bands as players (same caps, same mitigation lanes, same hit-chance clamps), so combat reads as fair. They do not use the player's seven-stat growth curve; their numbers are generated against the party's actual scale.
- **Authoring speed.** A designer authors an archetype profile and a handful of overrides. The engine generates the rest from the party snapshot.
- **Readability.** Every enemy behavior the player can react to is telegraphed, per [[RTwP Combat Core]] → Telegraphs & Readability.

## The Party Snapshot

Enemy generation is anchored to a snapshot of the party, not to an abstract level curve. To preserve the "Upgrade Feel" and prevent treadmill parity, the game uses a **Lagging Snapshot**.

- **Running average:** While in the Hub, the game maintains a running average of the party's **Effective Stats** (Inherent + gear + passives).
- **The Lagging Snapshot (Expedition N-1):** For an unchanged party composition, an expedition uses the previous expedition's frozen snapshot. The Hub party-swap exception below immediately recalculates that anchor when the active roster changes.
- **The Power Spike Loop:** With the same party composition, the lagging anchor is intended to preserve a run in which newly acquired power outperforms the enemy curve before the snapshot catches up. Swapping an active party member invokes the immediate-recalculation exception. The precise capture point for an unchanged roster still needs to be reconciled with the running-average timeline.
- **What is included:** Inherent stats, gear bonuses, passives, and Skill Levels earned in previous runs.
- **What is excluded:** Buffs, temporary statuses, and any runtime modifiers.
- **Averaged, not summed:** Per-enemy quality scales off the *average*, so a bigger party does not inflate individual enemies. Encounter count handles party size.
- **Hub Party-Swap Exception:** When any active party member is swapped in the Hub, immediately recalculate the Lagging Snapshot using the updated party composition. Include inherent stats, gear bonuses, passives, and Skill Levels; exclude temporary buffs and runtime modifiers. Continue to average rather than sum and retain the Gear Damping Weight. This changes the anchor for the next expedition; it does not rescale enemies during a running expedition. See [[Hub & Persistence]].
- **New Hire Protection:** Adding a low-level recruit to the active party can lower its average. The Hub party-swap recalculation makes that updated composition available to the next expedition; merely hiring a recruit who stays behind does not change the active-party average.
- **First Expedition:** The very first expedition of a new game simply uses the hire-time snapshot of the starting party.

### Gear Damping Weight

If gear fed the snapshot at full weight, stronger gear would produce proportionally stronger enemies and upgrades would net to zero (a treadmill). To preserve the locked Upgrade Feel principle, the gear-and-passive portion of the snapshot is damped.

- **Gear Damping Weight (default 0.5, tunable):** The inherent/level portion of the snapshot feeds generation at full weight. The gear+passive delta feeds at this weight.
- Plain example: if new gear raises the party's average damage output by 20%, generated enemy numbers rise by roughly 10%. The party nets roughly 10% ahead. Upgrades still pull you forward; zones stay calibrated.
- Raise the weight if playtests show gear feeling weak. Lower it if zones feel steamrolled. Lives in `TuningConfig`.

## Enemy Stat Generation

Enemies do not have STR/DEX/VIT/AGI/INT/WIS/LCK or growth curves. They have **generated flat derived values**, anchored to the snapshot.

### Generated Lanes

At spawn, the engine produces:

- **Max Health**
- **Accuracy** (rolls against player Dodge)
- **Dodge Chance %** (rolls against player Accuracy)
- **Parry Chance %** (if the archetype parries)
- **Block Chance % and Block Mitigation %** (if the archetype carries a shield)
- **Armor %** (physical mitigation)
- **Magic Resistance %** (blanket elemental mitigation), plus any authored specific elemental resistances
- **Anti-Crit %** (small, authored or generated)
- **Damage profile:** base range + damage type split
- **Auto-Attack Speed**

Generation formula (conceptual): `value = snapshot_anchor(lane) × archetype_multiplier × zone_tier × rank_offset`, with the gear portion of the anchor damped by the Gear Damping Weight.

### Shared Caps (Band Discipline applies to enemies)

Enemies are clamped to the same bands as players, so no enemy can ever sit outside the math the player understands:

- Dodge: 75% max
- Parry: 25% max
- Block Chance: 30% max; Block Mitigation: 75% hard cap
- Armor: 75% max
- Magic Resistance: 40% blanket max; 75% per-element total max
- Final hit chance on both sides: clamped 5–95%

### Feel Targets as Generation Constraints

Generation is not free-form. It solves toward the locked feel targets in [[Stat Math & Derived Values]]:

- Trash time-to-kill ~30 seconds under party focus.
- Boss fights up to ~3 minutes.
- A dodge-focused tank is hit 40–60% of the time.
- Calibration scenarios (trash pack, miniboss, boss vs. level 10/30/50 reference builds) validate the generator, per the Tuning Protocol.

### Authored Enemy Fields (the Resource)

The designer authors:

- **Archetype** (see below) and its multiplier profile.
- **Rank offsets:** trash +0, elite +2-equivalent, boss +5-equivalent (expressed as multipliers).
- **Ability list** (enemies use the same ability/telegraph framework as players).
- **Vulnerabilities and specific resistances** (overrides on top of generated values).
- **CC Thresholds and immunities.**
- **Leash radius.**
- **Threat modifiers** (e.g., an enemy ability that generates extra threat on the tank).
- **Tags** for AI, loot pools, and Perception queries.

Everything else is generated. Adding a new enemy should require zero GDScript edits, per [[Coding Principles]].

### Example Archetype Profiles (provisional)

| Archetype | HP | Armor | MR | Dodge | Accuracy | Damage | Speed |
|---|---|---|---|---|---|---|---|
| Brute | ×1.6 | ×1.5 | ×0.5 | ×0.5 | ×0.9 | ×1.3 | slower |
| Swarm | ×0.4 | ×0.5 | ×0.8 | ×1.5 | ×0.9 | ×0.5 | faster |
| Caster | ×0.6 | ×0.5 | ×1.5 | ×0.8 | ×1.1 | ×1.1 | ranged |
| Artillery | ×0.7 | ×0.7 | ×1.0 | ×0.6 | ×1.2 | ×1.6 | slow, long range |
| Support | ×0.6 | ×0.8 | ×1.2 | ×1.0 | ×0.9 | ×0.4 | medium |
| Elite | ×2.5 | ×1.3 | ×1.3 | ×1.1 | ×1.1 | ×1.6 | varies |
| Boss | ×8–12 | ×1.4 | ×1.4 | ×1.0 | ×1.2 | ×2.0 | varies |

### Zone Tier Multipliers (provisional)

Zones apply a difficulty multiplier on top of the snapshot so two zones can feel different for the same party: starter ×0.9, standard ×1.0, veteran ×1.2, endgame ×1.4+. Authored per zone.

## Threat & Aggro (Enemy Side)

Players generate Threat per [[RTwP Combat Core]]. This section defines how enemies read it.

- **Threat table:** Every enemy maintains its own table of valid hostile units and their Threat values.
- **Default targeting:** Highest valid Threat.
- **No decay:** Threat does not decay during combat. It clears on leash or death.
- **Sticky Aggro (locked):** An enemy does not switch targets unless a new target exceeds the current target's Threat by **10% (melee range)** or **30% (outside melee range)**. This prevents ping-pong targeting and makes positioning meaningful.
- **Taunt override:** A successful Taunt bypasses Sticky Aggro, setting the taunter's Threat to current highest +1 (or forcing target per the taunt's authored behavior).
- **Stealth interaction:** A Stealthed unit remains in the table but is not a valid target (see [[RTwP Combat Core]] → Stealth). The enemy retargets to the next valid highest Threat and moves toward last known positions. Threat is not cleared.
- **Forced Target:** Enemy abilities or statuses may apply `Forced Target`, overriding the table per [[Status Effects Schema]].
- **Multi-enemy:** Each enemy resolves its own table independently. Packs do not share aggro.

### Healing Grace Interaction

The **1–2 second healer threat grace period** delays enemy target switches caused by healing while healing threat accumulates normally. Show a visible UI indicator. Exact trigger/refresh behavior and interaction with Sticky Aggro remain open in [[RTwP Combat Core]]. Grace does not erase threat or cause ordinary threat to decay.

### Leashing

If an enemy is pulled beyond its authored leash radius:

- It becomes Untargetable and immune to damage.
- Its Threat table clears.
- Its Health regenerates to full rapidly.
- It returns to its spawn point and resumes idle behavior.

Leashing prevents exploit-pulling and keeps zone pacing intact.

## Enemy Archetypes

- **Brute:** High Health and Armor, low MR, slow swings. Tests physical mitigation, Armor Shred, and kiting.
- **Swarm:** Low Health, high Dodge, fast attacks. Tests Accuracy, AoE, and multi-target threat.
- **Caster:** Ranged, high MR, telegraphed avoidable AoEs. Tests Magic Resistance, interrupts, and positioning.
- **Artillery:** Slow, long range, heavy hits. Tests line-of-sight breaking and priority targeting.
- **Support:** Buffs allies or debuffs players. Tests priority targeting and CC.
- **Elite:** A base archetype with one unique mechanical twist and higher rank offsets.
- **Boss:** See below.

## Bosses & Elites

### CC Threshold & Stagger

Trash mobs are CC-susceptible unless authored otherwise. Elites and Bosses use a threshold system so CC is rewarding but never a stun-lock.

- **CC Meter:** Fills when CC effects land, by authored CC Weight (provisional examples: 2s Stun = 20 points, 5s Slow = 10 points, Knockback = 15 points).
- **Stagger:** At 100 points, the boss Staggers (provisional: 3s stun, +20% damage taken) and the meter resets.
- **Immunity windows:** During Stagger recovery or authored phases, the boss is fully CC-immune. Floating text ("Immune: Stun") appears per readability rules.
- **Transparency:** The CC Meter is inspectable (visible bar or Perception reveal), per Transparency Over Mystery.

### Phases

Bosses have authored phase thresholds (e.g., 70% / 40% Health) that change behavior, add abilities, or alter telegraphs. Phase changes are telegraphed and logged.

### Enrage Timers — PARKED

**Not locked.** Enrage timers are tabled for later discussion. In a single-player game they risk punishing tactical, deliberate play, which conflicts with our pacing identity. Alternatives to evaluate later: escalating phase pressure, stacking authored debuffs over long fights, optional challenge modifiers, or nothing at all. Revisit during boss content design.

## Vulnerabilities & Resistances

- Enemies use the same Physical/Elemental split as players ([[Core Stats & Progression]]): Slash/Pierce/Blunt vs. Armor; Fire/Frost/Lightning/Holy/Nature/Dark vs. Magic Resistance.
- **No damage immunities.** Enemies may resist heavily or be vulnerable, but never take 0% of a damage type. Only CC and statuses may be fully immune.
- **The boss-killer fantasy:** Archetype mitigation biases make pure-damage weapons meaningful. A Brute with high Armor and low MR is punished by magic; a Caster with high MR and high Dodge is punished by accurate physical bursts.
- Vulnerabilities and specific resistances are authored overrides on generated values, visible via Perception or Hub Intel.

## Enemy Abilities, Telegraphs, and Positioning

- Enemies use the same ability framework, cast bars, and telegraph rules as players.
- Enemy casts are interruptible for their full duration unless explicitly authored uninterruptible.
- **No global positional bonuses for enemies.** Symmetric with the player rule: no automatic flank/rear/height bonuses. Positional damage exists only as an explicitly authored enemy ability (e.g., an assassin's backstab), telegraphed like any other.

## Enemy Statuses

- Enemies receive player-applied statuses per [[Status Effects Schema]] (Burn, Bleed, Slow, Stun, Marked, etc.).
- Immunities are authored per enemy or rank. Failed applications show floating text.
- Enemy-applied statuses on players use the same schema and are dispellable per their authored rules.

## Loot & Progression Hooks

- Enemy rank and archetype feed the zone loot pool tier weights ([[Loot, Drops & Economy]]): trash favors T1–T2, elites T2–T3, bosses T3–T4.
- Skill XP is awarded per qualifying action, rather than generated from defeated enemies at encounter end. Any enemy rank/difficulty modifiers to action XP remain tuning work; do not reuse the old post-combat pool rule. See [[Skills & Proficiencies]].
- Base Shell Variants and Item Levels must respect the Gear Damping Weight: gear that pulls the party ahead also raises the snapshot partially, so item-level curves and damping must be tuned together ([[Item Levels & Scaling]], parked).

## V1 Enemy Sandbox (Hand-Authored)

For V1, the four test dummies below are **hand-authored with fixed flat values**, bypassing the generator. Deterministic numbers make math validation and debugging straightforward. The snapshot generator integrates in V2 alongside real zones.

### 1. Ironclad Brute
- High HP, 40% Armor, 0% MR, low Dodge, slow swings, heavy Blunt damage.
- Tests: player Armor mitigation, Armor Shred, Fire magic bypassing Armor, kiting.

### 2. Ember Caster
- Low HP, low Armor, 30% MR, ranged Fire, telegraphed avoidable AoE.
- Tests: player Magic Resistance, interrupts, gap-closing, Dodge vs. telegraphs.

### 3. Skittering Swarm
- Very low HP, 0% Armor, 30% Dodge, fast Pierce attacks, applies Bleed.
- Tests: Accuracy vs. Dodge, AoE clearing, healing through DoTs, Dodge-stripping utilities.

### 4. Pack Alpha (Mini-Boss)
- Moderate HP and mitigation, spawns with 2 Swarms, CC-immune until 30% of Max Health is dealt (threshold variant).
- Tests: threat holding via Bellow, mitigation buffs under pressure, add-management and target swapping.

## Parked / Open Questions

- **Enrage timers** (see above).
- **Enemy crit defaults:** currently enemies do not crit unless authored. Whether generated Anti-Crit or crit chance becomes standard for elites/bosses is a tuning question.
- **Enemy LCK:** none. Luck remains a player-side stat.
- **Search behavior depth:** how long enemies investigate last-known positions while all targets are Stealthed. Prototype-level detail.
- **Boss CC Meter visibility:** visible bar vs. Perception-only reveal. UI decision.

## Confirmed Decisions

- **Stat architecture:** generated flat derived values anchored to a party snapshot; no enemy growth curves. Symmetrical bands, not symmetrical formulas.
- **Snapshot:** Lagging Snapshot (Expedition N-1) for an unchanged party composition; recalculate immediately when an active party member is swapped in the Hub. Include inherent stats, gear, passives, and Skill Levels; exclude temporary buffs and runtime modifiers. Average rather than sum. Exact capture timing for an unchanged roster remains open.
- **Gear Damping Weight:** default 0.5, tunable; preserves Upgrade Feel against treadmill parity.
- **Sticky Aggro:** +10% melee / +30% ranged to switch targets; Taunt bypasses.
- **No global positional bonuses** for enemies, symmetric with players.
- **Shared caps:** enemies clamp to the same derived-stat bands as players.
- **Enrage timers:** parked, not locked.
- **V1:** hand-authored dummies; generator lands in V2.