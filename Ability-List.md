[[Home]] > [[Classless Characters]] > [[Abilities & Spells]] > [[Ability List]]

# Ability List

This page catalogs the executable Abilities and Spells available to characters. Abilities are unlocked by reaching specific thresholds in their associated [[Skill List|Skills]]. 

**Universal Rule:** At Skill Level 1, all martial and ranged weapon skills grant the universal ability **Strong Strike**. This ability modifies the next auto-attack to guarantee a hit and deal 1.2x damage. It scales with the equipped weapon's stats and grants Skill XP only to that specific weapon skill.

## V1 Prototype Abilities
The following abilities are implemented in the V1 Prototype to test the core combat math, resource systems, and threat mechanics.

### 1. Sword (Weapon)
*   **Level 1 - Strong Strike (Universal):** Modifies next auto-attack. Guaranteed hit, 1.2x damage.
*   **Level 2 Choice A - Severing Arc (Active):** (Stamina) AoE cone in front. Deals Slash/Pierce split damage and applies `Bleed` (Physical DoT).
*   **Level 2 Choice B - Parry Mastery (Passive):** Increases Parry Chance cap by 5% and grants a free counter-attack on successful Parry.

### 2. Bow (Weapon)
*   **Level 1 - Strong Strike (Universal):** Modifies next auto-attack. Guaranteed hit, 1.2x damage.
*   **Level 2 Choice A - Piercing Volley (Active):** (Stamina) Fires 3 arrows in a cone. Each arrow deals Pierce damage.
*   **Level 2 Choice B - Hawk Eye (Passive):** Increases Accuracy and Critical Strike Chance with Bows by 10%.

### 3. 1-Handed (Support)
*   **Level 1 - Skirmisher's Cut (Active):** (Stamina) Low-cost attack. Triggers a reduced Global Cooldown (0.8s).
*   **Level 2 Choice A - Riposte (Active):** (Stamina) Enters a defensive stance for 1.5s. If hit, fully mitigates damage and triggers an automatic counter-attack.
*   **Level 2 Choice B - Fluid Motion (Passive):** Reduces the Stamina cost of all 1-Handed martial abilities by 15%.

### 4. Shield (Support)
*   **Level 1 - Bulwark Slam (Active):** (Stamina) Blunt damage. Interrupts enemy casts and generates high Threat.
*   **Level 2 Choice A - Shield Charge (Active):** (Stamina) Dashes forward, dealing Blunt damage and applying `Stun` (CC Threshold check) to the first enemy hit.
*   **Level 2 Choice B - Reinforced Bulwark (Passive):** Increases Block mitigation value from 50% to 60%.

### 5. Heavy Armor (Armor)
*   **Level 1 - Bellow (Active):** (Stamina) AoE Threat generation. Applies `Slow` status to all enemies.
*   **Level 2 Choice A - Fortify (Active):** (Stamina) Grants a `Buff` increasing Armor Rating by +40 for 5 seconds.
*   **Level 2 Choice B - Unbreakable (Passive):** Grants immunity to Knockback and reduces Stun duration by 50%.

### 6. Light Armor (Armor)
*   **Level 1 - Tumble (Active):** (Stamina) Rolls forward a set distance, passing through enemies.
*   **Level 2 Choice A - Feint (Active):** (Stamina) Drops all Threat to 0. Grants `Stealthed` status (Untargetable) for 3 seconds.
*   **Level 2 Choice B - Evasion Mastery (Passive):** Increases Dodge Chance cap by 5% and grants +5% Movement Speed.

### 7. Fire Magic (Magic)
*   **Level 1 - Fireball (Active / Cantrip):** (Mana) Ranged projectile. Deals Fire damage and applies `Burn` (Magical DoT).
*   **Level 2 Choice A - Magma Fissure (Active):** (Mana) AoE ground-targeted circle. Tagged **`Unavoidable`** (bypasses Dodge/Parry/Block).
*   **Level 2 Choice B - Ignite (Passive):** Critical Strikes against Burning targets deal an additional 50% damage (2.5x total multiplier).

### 8. Light Magic (Magic)
*   **Level 1 - Mending Light (Active / Cantrip):** (Mana) Single-target small heal. Low mana cost. Generates **1.5x Threat**, split evenly across engaged enemies. *(Note: The large heal, Sanctified Light, is tabled for a later threshold in the full ability design pass).*
*   **Level 2 Choice A - Radiant Rebuke (Active):** (Mana) Ranged Holy projectile. Deals Light damage.
*   **Level 2 Choice B - Aura of Warding (Passive):** Grants a persistent aura that increases Magic Resistance for self and nearby allies by 5%.

### 9. Perception (Utility)
*   **Level 1 - Scrutiny (Active):** (No Cost) Instantly reveals target's resistances, vulnerabilities, and immunities.
*   **Level 2 Choice A - Mark Target (Active):** (Stamina) Applies `Marked` status. Target takes +10% damage from the caster.
*   **Level 2 Choice B - Weak Point Analysis (Passive):** Attacks against `Marked` or `Analyzed` targets gain +10% Accuracy and +10% Armor Penetration.

---

### Design Notes & Future Expansions
*   **Wand Conversion:** Wands currently deal physical damage based on their INT scaling. A future early-game passive ability (e.g., *Arcane Channeling*) will be introduced to convert 100% of Wand physical damage into Magic damage, allowing it to bypass physical Armor and be mitigated by Magic Resistance.
*   **Strong Strike Upgrades:** The universal *Strong Strike* ability will eventually receive thematic upgrades at higher skill thresholds (e.g., *Mighty Cleave* for Sword, *Sniper's Focus* for Bow).