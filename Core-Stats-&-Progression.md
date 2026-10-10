[[Home]] > [[Classless Characters]] > [[Core Stats & Progression]]

# Core Stats & Progression

This page defines the core attributes, damage types, and defensive proficiencies that govern combat efficacy and character growth.

## The Core Stat Array

All characters are governed by seven core stats.

- **STR (Strength):** Governs Physical Power. Damage scaling is determined by the equipped weapon item's authored 70/30 profile (see [[Weapon Data Model]]). The Sword skill's default profile is 70 STR / 30 DEX; individual items may deviate. STR also feeds the Sword skill's Growth Split for `accumulated_skill_bonus`.
- **DEX (Dexterity):** Governs Precision. Damage scaling is determined by the equipped weapon item's authored 70/30 profile. The Dagger skill's default profile is 70 DEX / 30 AGI; individual items may deviate. DEX also feeds the Dagger skill's Growth Split for `accumulated_skill_bonus`.
- **VIT (Vitality):** Governs Maximum Health.
- **AGI (Agility):** Governs Dodge Chance (Avoidance). Protects against both Physical Attacks and Projectile Magic. *(Note: Base movement speed is static for all characters to preserve RTwP tactical positioning; AGI does not increase movement speed).*
- **INT (Intellect):** Governs Maximum Mana capacity and Magic Damage (including Magical DoTs).
- **WIS (Wisdom):** Governs Mana Regeneration rate, Healing Amount (including HoTs), and **Magic Resistance** (Mitigation against elemental damage).
- **LCK (Luck):** Governs **Critical Strike Chance** universally. Applies to physical attacks, magical spells, DoTs, and HoTs. LCK does not create a separate damage classification; an LCK-scaling source still deals its authored physical or magical damage.

## Accuracy and Mitigation

To ensure fairness and eliminate "gearing taxes", Accuracy and Mitigation are decoupled from the core stat array.

- **Accuracy (Chance to Hit):** Derived entirely from **Skill Level**. A character with Level 30 *Sword* has 30 Accuracy; a character with Level 30 *Fire Magic* has 30 Accuracy when casting direct Fire spells. This rolls against the target's AGI (Dodge).
- **Status Application:** To eliminate "Double-RNG", statuses do not have a separate proc chance. If an ability explicitly states it applies a status "On Hit" (e.g., a Fireball applying Burn), the status is guaranteed to apply as long as the attack successfully bypasses the target's Dodge.

## Damage Types & Split Calculation

Damage and mitigation are split into **Physical** and **Elemental** categories.

- **Physical Types:** Slash, Pierce, Blunt.
- **Elemental Types:** Fire, Frost, Lightning, Holy, Nature, Dark.
- **No Damage Immunities:** Enemies may have high Resistances or Vulnerabilities to specific damage types, but they are **never 100% immune** to damage. (Only Crowd Control and Status Effects may possess 100% Immunity or Thresholds).
- **Hybrid Weapons & Split Calculation:** Many weapons deal hybrid damage (e.g., a Sword might deal 70% Slash / 30% Pierce). To prevent hybrid weapons from trivializing the damage type system, the combat engine uses **Split Calculation**. The base damage is divided into separate "pockets" based on the weapon's percentages, and enemy resistances/vulnerabilities are applied to each pocket individually. This makes hybrid weapons reliable "generalist" tools, while 100% pure-damage weapons (like a 100% Blunt Hammer) serve as specialized "boss-killers" against vulnerable enemies.
- **Mitigation:** Physical damage is mitigated by **Armor** (gained from gear and Heavy Armor proficiency). Elemental damage is mitigated by **Magic Resistance** (governed by the WIS stat).

## Armor Proficiencies & Anti-Crit

Because VIT only governs Health, survivability and specialized mitigation are handled by a character's proficiency in their equipped armor type. All armor skills grant a scaling amount of **Anti-Crit** (Crit Reduction) to prevent specialized builds from being instantly deleted by critical strikes.

- **Heavy Armor:** Grants scaling **Armor Rating** (Physical Mitigation) and Anti-Crit.
- **Medium Armor:** Grants scaling **Maximum Health** bonuses and Anti-Crit.
- **Light Armor:** Grants scaling **Evasion (Bonus Dodge Chance)** and Anti-Crit. Enables the Dodge Tank archetype when paired with high AGI, and provides excellent survivability for spellcasters.

## Stat Progression & Growth

Character progression is designed to create meaningful choices regarding party composition and long-term investment.

### Base Stats and Diminishing Returns
Every recruit possesses a set of Base Stats upon hiring. These base stats dictate the character's **Growth Rate** per level. A recruit with a high starting STR will gain significantly more STR per level than a recruit with a low starting STR.
- **No Hard Cap:** Stats do not have a hard maximum limit. However, growth is subject to **diminishing returns** as stats get higher, preventing early-game "God-mode" characters while rewarding extreme long-term investment. Endgame enemy and equipment scaling will accommodate massive stat pools.

### Skill-Driven Stat Growth
Stat growth is directly influenced by a character's active skill investments. Equipping and using specific [[Skills & Proficiencies]] grants minor, targeted stat growth bonuses per level.
- *Example:* Using the *Sword* skill (Growth Split: 70 STR / 30 DEX) permanently increases the character's inherent STR and DEX growth every time they level up, regardless of whether the specific sword item they're holding deviates from the default damage profile.