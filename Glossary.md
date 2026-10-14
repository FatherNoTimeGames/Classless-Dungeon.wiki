[[Home]] > [[Glossary]]

# Glossary

A quick reference for design terminology. Linked system pages contain the full rules and prototype scope. Numeric tuning remains provisional.

## A

- **[[Accuracy|Skills & Proficiencies]]:** Measure of mastery with equipped tools. Derived from Skill Level. Rolls against Dodge Chance.

- **[[Affix Block|Affixes & Modularity]]:** Reusable, authored component attached to item shells. Provides stat bonuses, damage modifiers, status effects.

- **[[Anti-Crit|Stat Math & Derived Values]]:** Defensive stat reducing incoming critical strike chance. Granted by armor proficiency skills (0.25% per level).

- **[[Armor Rating|Armor Data Model]]:** Flat value from equipped armor contributing to physical damage mitigation.

- **[[Auto-Attack|Weapon Data Model]]:** Universal toggleable ability firing on weapon's independent timer. Does not trigger GCD.

## B

- **[[Base Shell|Affixes & Modularity]]:** Foundational item template defining its slot and inherent weapon/armor properties. Armor shells may carry a set-family tag. Stat bonuses are affix-block properties.

- **[[Block|RTwP Combat Core]]:** Defensive roll partially mitigating incoming damage. Governed by equipped Shield.

- **[[Buff|Buffs List]]:** Beneficial status effect applied to allies or self.

## C

- **[[CC (Crowd Control)|Enemy Design & Threat]]:** Status effects restricting enemy movement or actions (Stun, Slow, etc.).

- **[[CC Threshold|Enemy Design & Threat]]:** Meter filling when CC effects land on elites/bosses. At 100 points, enemy Staggers.

- **[[Coverage Weight|Gear Slots & Silhouette]]:** Determines how much each armor piece contributes to Skill XP Pool distribution.

- **[[Crafting Scraps|Loot, Drops & Economy]]:** Generic crafting currency obtained by salvaging unwanted items.

- **[[Critical Strike|Stat Math & Derived Values]]:** Damage multiplier (2.0×) triggered by attacker's Luck stat vs defender's Anti-Crit.

## D

- **[[Damage Classification|Abilities & Spells]]:** Physical or magical classification used to route mitigation. Magical sources include elemental and generic magic damage.

- **[[Damage Type|Core Stats & Progression]]:** Specific damage categories: Slash, Pierce, Blunt, Fire, Frost, Lightning, Holy, Nature, Dark.

- **[[Debuff|Debuffs List]]:** Harmful status effect applied to enemies.

- **[[Directive|Tactical Directives]]:** Single rule in character's Tactical Directives. 10 directive slots per character.

- **[[Dodge|RTwP Combat Core]]:** Primary avoidance roll. Governed by AGI and Light Armor proficiency.

- **[[Drop Engine|Loot, Drops & Economy]]:** Bounded procedural generation system assembling items from base shells and affix blocks.

## E

- **[[Effective Stats|Stat Math & Derived Values]]:** Inherent Stats + gear + buffs + passives. Used for all combat calculations.

- **[[Expedition|Hub & Persistence]]:** Dungeon run where party explores zones, fights enemies, collects loot.

- **[[Expedition Materials|Loot, Drops & Economy]]:** Specific materials dropping from enemies, used in crafting.

## F

- **[[Forced Stealth|RTwP Combat Core]]:** Explicit forced-stealth effects have a maximum 3-second untargetable window and an earlier provisional 3–5 minute cooldown estimate for repositioning or follow-up abilities, now under review against the newer roughly one-minute mission-pacing guideline. See RTwP Combat Core for state and break-rule details.

## G

- **[[GCD (Global Cooldown)|RTwP Combat Core]]:** Per-unit cooldown applied after most activated abilities. Current baseline 1.2 seconds; a rounded 1.0-second replacement is proposed. Personal cooldowns run concurrently with the GCD; do not add the durations. Both timers must allow an action.

- **[[Gear Damping Weight|Enemy Design & Threat]]:** Tuning parameter (default 0.5) reducing how much gear upgrades affect party snapshot.

- **[[Growth Split|Skill List]]:** 70/30 primary/secondary stat split defining how skill feeds accumulated_skill_bonus.

## H

- **[[Hand Share XP|Skills & Proficiencies]]:** A provisional baseline, open to discussion and tuning, for distributing a qualifying weapon action's XP budget by equipped hands. Auto-attack budgets scale with attack interval; current dual-1H and fist/bare-hand configurations use five shares, and 2H uses three. Recipients and weights may change; distribution conserves each action's budget.

- **[[Healer Threat Grace|RTwP Combat Core]]:** A provisional 1–2 second window that delays enemy target switches caused by healing while healing threat accumulates normally. Show a visible UI indicator; trigger/refresh details remain open.

- **[[Hub|Hub & Persistence]]:** Between-mission base for managing party, upgrading equipment, training skills.

- **[[Hub Intel|Hub & Persistence]]:** Hub upgrade providing general enemy info about mission before departure.

## I

- **[[Inherent Stats|Stat Math & Derived Values]]:** stat_base + all accumulated stat_growth. Used for leveling growth formula. Excludes gear.

## L

- **[[Lagging Snapshot|Enemy Design & Threat]]:** The prior-expedition party anchor used for enemy generation, with an immediate Hub party-swap recalculation exception. Temporary buffs are excluded.

- **[[Leashing|Enemy Design & Threat]]:** When enemy pulled beyond leash radius, becomes untargetable, clears threat, regenerates health.

## M

- **[[Magic Resistance|Stat Math & Derived Values]]:** Blanket mitigation from WIS, capped at 40%, plus specific elemental resistance from gear, passives, or statuses; total resistance to each element is capped at 75%.

- **[[Mana|Resources: Stamina & Mana]]:** Resource consumed by spells, magical buffs/debuffs, healing magic. Maximum scales with INT, regeneration scales with WIS.

## P

- **[[Parry|RTwP Combat Core]]:** Secondary avoidance roll. Governed by equipped Weapon Skill Level. Fully mitigates damage.

- **[[Party Snapshot|Enemy Design & Threat]]:** The averaged party anchor used for enemy generation, including inherent stats, gear, passives, and Skill Levels while excluding temporary modifiers.

- **[[Pause Commands|RTwP Combat Core]]:** Tactical commands issued while game is paused. Each unit can queue max 3 commands.

- **[[Pity Timer|Loot, Drops & Economy]]:** Later-prototype bad-luck protection guaranteeing at least a specified quality tier after its eligible threshold. V1 uses basic drop rates.

## Q

- **[[Quality Tier|Loot, Drops & Economy]]:** Item rarity classification (T0-T5). Determines point budget for affix blocks.

## R

- **[[Relative Delta Rule|Stat Math & Derived Values]]:** Design principle that gear bonuses should be small (+1 to +5) so upgrades feel impactful.

- **[[RTwP (Real-Time-with-Pause)|RTwP Combat Core]]:** Combat system where game runs in real-time but can be paused to issue tactical commands.

## S

- **[[Set Family|Affixes & Modularity]]:** Thematic family tag on armor base shells. Wearing 2/3/4 pieces activates set bonuses.

- **[[Signature Block|Affixes & Modularity]]:** Hand-authored affix outside the generator pool. It consumes no budget points and is deferred from V1.

- **[[Skill|Skills & Proficiencies]]:** Foundational training in weapon type, support stance, armor type, magic school, or utility discipline.

- **[[Skill XP Per Action|Skills & Proficiencies]]:** Each qualifying action produces an XP budget distributed to eligible skills. Weapon/support XP uses equipped-hand shares and conserves the total budget. This replaces the old end-of-encounter Skill XP Pool.

- **[[Split Calculation|Core Stats & Progression]]:** System for hybrid weapons dividing damage into pockets by damage type percentages.

- **[[Stagger|Enemy Design & Threat]]:** At the elite/boss CC threshold, apply the authored stagger. Provisional baseline: 100 points, a 3-second stun, and +20% damage taken; recovery immunity prevents stun-locking.

- **[[Stamina|Resources: Stamina & Mana]]:** Resource consumed by physical/martial abilities. Baseline maximum: 100. Regenerates quickly.

- **[[Stat Growth|Stat Math & Derived Values]]:** Formula: (stat_base × 1.0 ÷ (stat_current + 5)) + accumulated_skill_bonus.

- **[[Stealth|RTwP Combat Core]]:** A targeting state that retains threat and suppresses auto-attacks. Existing source-attributed DoT ticks do not break the source's stealth; taking damage and new hostile actions can.

- **[[Sticky Aggro|Enemy Design & Threat]]:** Enemy threat system where enemies don't switch targets unless new target exceeds current by +10% (melee) or +30% (ranged).

## T

- **[[Tactical Directives|Tactical Directives]]:** Player-programmed behavior logic for party members. 10 directive slots per character.

- **[[Telegraph|RTwP Combat Core]]:** Visual/audio indicator of incoming enemy action. All reactable enemy behaviors are telegraphed.

- **[[Threat|RTwP Combat Core]]:** Value determining enemy targeting. 1 damage = 1 threat, 1 effective healing = 1.5 threat.

- **[[Training Grounds|Hub & Persistence]]:** Hub feature where recruits left behind can passively gain Skill XP in chosen weapon/armor.

## V

- **[[Vulnerability|Enemy Design & Threat]]:** When enemy takes increased damage from specific type. Visible via Perception or Hub Intel.
