[[Home]] > [[Classless Characters]] > [[Core Stats & Progression]]

# Core Stats & Progression

This page defines the core attributes, damage types, and defensive proficiencies that govern combat efficacy and character growth. 

## The Core Stat Array

All characters are governed by seven core stats. 

- **STR (Strength):** Governs Physical Power. Increases the damage of physical attacks based on the equipped weapon's specific STR scaling profile.
- **DEX (Dexterity):** Governs Precision. Increases the damage of physical attacks based on the equipped weapon's specific DEX scaling profile.
- **VIT (Vitality):** Governs Maximum Health.
- **AGI (Agility):** Governs Dodge Chance (Avoidance). Protects against both Physical Attacks and Projectile Magic. *(Note: Base movement speed is static for all characters to preserve RTwP tactical positioning; AGI does not increase movement speed).*
- **INT (Intellect):** Governs Maximum Mana capacity and Magic Damage (including Magical DoTs).
- **WIS (Wisdom):** Governs Mana Regeneration rate, Healing Amount (including HoTs), and **Magic Resistance** (Mitigation against elemental damage).
- **LCK (Luck):** Governs **Critical Strike Chance** universally. Applies to physical attacks, magical spells, DoTs, and HoTs. 

## Accuracy and Mitigation

To ensure fairness and eliminate "gearing taxes", Accuracy and Mitigation are decoupled from the core stat array.

- **Accuracy (Chance to Hit):** Derived entirely from **Skill Level**. A character with Level 30 *Sword* has 30 Accuracy; a character with Level 30 *Fire Magic* has 30 Accuracy when casting direct Fire spells. This rolls against the target's AGI (Dodge).
- **Status Application:** To eliminate "Double-RNG", statuses do not have a separate proc chance. If an ability explicitly states it applies a status "On Hit" (e.g., a Fireball applying Burn), the status is guaranteed to apply as long as the attack successfully bypasses the target's Dodge.

## Damage Types & Resistances

Damage and mitigation are split into **Physical** and **Elemental** categories to encourage tactical weapon swapping and build diversity.

- **Physical Types:** Slash, Pierce, Blunt. (e.g., Skeletons may resist Slash/Pierce but take extra damage from Blunt).
- **Elemental Types:** Fire, Frost, Lightning, Holy, Shadow, etc.
- **Mitigation:** Physical damage is mitigated by **Armor** (gained from gear and Heavy Armor proficiency). Elemental damage is mitigated by **Magic Resistance** (governed by the WIS stat).

## Armor Proficiencies & Anti-Crit

Because VIT only governs Health, survivability and specialized mitigation are handled by a character's proficiency in their equipped armor type. All armor skills grant a scaling amount of **Anti-Crit** (Crit Reduction) to prevent specialized builds from being instantly deleted by critical strikes.

- **Heavy Armor:** Grants scaling **Armor Rating** (Physical Mitigation) and Anti-Crit.
- **Medium Armor:** Grants scaling **Maximum Health** bonuses and Anti-Crit.
- **Light Armor:** Grants scaling **Evasion (Bonus Dodge Chance)** and Anti-Crit. Enables the Dodge Tank archetype when paired with high AGI.

## Stat Progression & Growth

Character progression is designed to create meaningful choices regarding party composition and long-term investment. 

### Base Stats and Diminishing Returns
Every recruit possesses a set of Base Stats upon hiring. These base stats dictate the character's **Growth Rate** per level. A recruit with a high starting STR will gain significantly more STR per level than a recruit with a low starting STR. 
- **No Hard Cap:** Stats do not have a hard maximum limit. However, growth is subject to **diminishing returns** as stats get higher, preventing early-game "God-mode" characters while rewarding extreme long-term investment. Endgame enemy and equipment scaling will accommodate massive stat pools.

### Skill-Driven Stat Growth
Stat growth is directly influenced by a character's active skill investments. Equipping and using specific [[Skills & Proficiencies]] grants minor, targeted stat growth bonuses per level.
- *Example:* Equipping a Sword skill (which scales 70% STR / 30% DEX) grants a proportional STR/DEX growth bonus. 