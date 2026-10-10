[[Home]] > [[Classless Characters]] > [[Abilities & Spells]] > [[Ability List]]

# Ability List

This page catalogs the executable Abilities and Spells available to characters. Abilities are unlocked by reaching specific thresholds in their associated [[Skill List|Skills]].

**Universal Rule:** At Skill Level 1, all martial and ranged weapon skills grant the universal ability **Strong Strike**. This ability modifies the next auto-attack to guarantee a hit and deal 1.2x damage. It scales with the equipped weapon's stats and grants Skill XP only to that specific weapon skill.

## V1 Prototype Abilities
The following abilities are implemented in the V1 Prototype to test the core combat math, resource systems, and threat mechanics. Resource costs are calibrated against the Level 1 baseline pools (100 Stamina; ~80 Mana).
- **Damage Cantrips (5% of L1 Mana / ~4 Mana):** Highly spammable fillers that can be cast almost every GCD without draining the mana pool.
- **Healing Cantrips (~15-20% of L1 Mana / ~12-15 Mana):** Slightly less spammable to prevent heal-spamming and manage healing threat.
- **Heavy Hitters (30-40% of L1 Pool / 25-35 Stamina/Mana):** Cooldown-style abilities used 2 or 3 times per fight.

### 1. Sword (Weapon)
*   **Level 1 - Strong Strike (Universal):** (10 Stamina) Modifies next auto-attack. Guaranteed hit, 1.2x damage.
*   **Level 2 Choice A - Severing Arc (Active):** (25 Stamina) AoE cone in front. Deals Slash/Pierce split damage and applies `Bleed` (Physical DoT).
*   **Level 2 Choice B - Parry Mastery (Passive):** Increases Parry Chance cap by 5% and grants a free instant counter-attack on successful Parry (bypasses GCD and auto-attack timer).

### 2. Bow (Weapon)
*   **Level 1 - Strong Strike (Universal):** (10 Stamina) Modifies next auto-attack. Guaranteed hit, 1.2x damage.
*   **Level 2 Choice A - Piercing Volley (Active):** (25 Stamina) Fires 3 arrows in a cone. Each arrow deals Pierce damage.
*   **Level 2 Choice B - Hawk Eye (Passive):** Increases Accuracy and Critical Strike Chance with Bows by 10%.

### 3. 1-Handed (Support)
*   **Level 1 - Skirmisher's Cut (Active):** (8 Stamina) Low-cost attack. Triggers a reduced Global Cooldown (0.8s).
*   **Level 2 Choice A - Riposte (Active):** (20 Stamina) Enters a defensive stance for 1.5s. If hit, fully mitigates damage and triggers an automatic counter-attack.
*   **Level 2 Choice B - Fluid Motion (Passive):** Reduces the Stamina cost of all 1-Handed martial abilities by 15%.

### 4. Shield (Support)
*   **Level 1 - Bulwark Slam (Active):** (20 Stamina) Blunt damage. Interrupts enemy casts and generates high Threat.
*   **Level 2 Choice A - Shield Charge (Active):** (30 Stamina) Dashes forward, dealing Blunt damage and applying `Stun` (CC Threshold check) to the first enemy hit.
*   **Level 2 Choice B - Reinforced Bulwark (Passive):** Increases Block mitigation value from 50% to 60%.

### 5. Heavy Armor (Armor)
*   **Level 1 - Bellow (Active):** (20 Stamina) AoE Threat generation. Applies `Slow` status to all enemies.
*   **Level 2 Choice A - Fortify (Active):** (30 Stamina) Grants a `Buff` increasing Armor Rating by +40 for 5 seconds.
*   **Level 2 Choice B - Unbreakable (Passive):** Grants immunity to Knockback and reduces Stun duration by 50%.

### 6. Light Armor (Armor)
*   **Level 1 - Tumble (Active):** (15 Stamina) Rolls forward a set distance, passing through enemies. Spammable mobility tool.
*   **Level 2 Choice A - Feint (Active):** (25 Stamina) Shifts the user into Stealthed targeting state and suppresses the auto-attack timer. Stealth persists until the user takes a deliberate offensive action (attack, ability cast, consumable use). Auto-attacks would break Stealth; suppressing them allows Stealth to hold. *(V1 placeholder; likely to be redesigned in the full ability pass).*
*   **Level 2 Choice B - Evasion Mastery (Passive):** Increases Dodge Chance cap by 5% and grants +5% Movement Speed.

### 7. Fire Magic (Magic)
*   **Level 1 - Fireball (Active / Cantrip):** (4 Mana) Ranged projectile. Deals Fire damage and applies `Burn` (Magical DoT). Designed as a highly spammable filler (~5% of L1 pool).
*   **Level 2 Choice A - Magma Fissure (Active):** (35 Mana) AoE ground-targeted circle. Tagged **`Unavoidable`** (bypasses Dodge/Parry/Block). Heavy resource sink for massive payoff.
*   **Level 2 Choice B - Ignite (Passive):** Critical Strikes against Burning targets deal an additional 50% damage (2.5x total multiplier).

### 8. Light Magic (Magic)
*   **Level 1 - Mending Light (Active / Cantrip):** (15 Mana) Single-target small heal. Generates **1.5x Threat**, split evenly across engaged enemies. Slightly less spammable than damage cantrips to manage healing threat. *(Note: The large heal, Sanctified Light, is tabled for a later threshold).*
*   **Level 2 Choice A - Radiant Rebuke (Active):** (4 Mana) Ranged Holy projectile. Deals Light damage. Standard spammable damage filler.
*   **Level 2 Choice B - Aura of Warding (Passive):** Grants a persistent aura that increases Magic Resistance for self and nearby allies by 5%.

### 9. Perception (Utility)
*   **Level 1 - Scrutiny (Active):** (0 Cost, 10s Cooldown) Instantly reveals target's resistances, vulnerabilities, and immunities. Information is free, but gated by a cooldown.
*   **Level 2 Choice A - Mark Target (Active):** (15 Stamina) Applies `Marked` status. Target takes +10% damage from the caster.
*   **Level 2 Choice B - Weak Point Analysis (Passive):** Attacks against `Marked` or `Analyzed` targets gain +10% Accuracy and +10% Armor Penetration.

---

### Design Notes & Future Expansions
*   **Wand Conversion:** Wands currently deal physical damage based on their INT scaling. A future early-game passive ability (e.g., *Arcane Channeling*) will be introduced to convert 100% of Wand physical damage into Magic damage, allowing it to bypass physical Armor and be mitigated by Magic Resistance.
*   **Strong Strike Upgrades:** The universal *Strong Strike* ability will eventually receive thematic upgrades at higher skill thresholds (e.g., *Mighty Cleave* for Sword, *Sniper's Focus* for Bow).
*   **Nature Magic HoT:** When Nature Magic is prototyped, its Level 1 default spell will be a Heal-over-Time (HoT) costing approximately **12-15 Mana**, following the same "slightly less spammable" healing cantrip rule as Mending Light.