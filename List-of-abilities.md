**Note**

Numbers in {} do not roll on every attack but are fixed and roll once when the skill drops as an essence.

### Active

| | |
| --- | --- |
| **Ability Name**: | Power Strike |
| **Type**: | Base Ability |
| **Description**: | Empower a melee strike with magic, making it stronger. Hits one enemy. |
| **Mana Cost**: | 5 |
| **Required Weapon Classes**: | Swords, Maces, Axes |
| **Effects**: | Deal physical damage based on physical damage times {1.5 to 2.5}. |

| | |
| --- | --- |
| **Ability Name**: | Power Shot |
| **Type**: | Base Ability |
| **Description**: | Empower a projectile shot from a non-magical ranged weapon with magic, making it stronger. Hits one enemy. |
| **Mana Cost**: | 7 |
| **Projectile Speed**: | 10 Blocks / 200ms |
| **Required Weapon Classes**: | Bows, Crossbows |
| **Effects**: | Deal physical damage based on physical damage times {1.25 to 2.25}. |

| | |
| --- | --- |
| **Ability Name**: | Magic Bolt |
| **Type**: | Base Ability |
| **Description**: | Shoot out a bolt of raw magical energy. Transfers a force on impact. Hits one enemy. |
| **Mana Cost**: | 10 |
| **Projectile Speed**: | 10 Blocks / 300ms |
| **Required Weapon Classes**: | Wands, Wizard Staffs |
| **Effects**: | Deal magical damage based on magical damage times {1.35 to 2.35}. |

### Ability Modifiers

| | |
| --- | --- |
| **Ability Name**: | Swing Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a melee ability to swing the weapon in an arc instead. Deals damage to all enemies standing in the arc's cone. |
| **Required Weapon Classes**: | Swords |
| **Can Modify** | Power Strike |
| **Effects**: | Adds an arc shaped area of effect to certain melee hit abilities. Damage of modified abilities is increased by {0.9 to 1.2} |

| | |
| --- | --- |
| **Ability Name**: | Melee Splash Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a melee ability to add a spherical area of effect at the point of impact, dealing damage to all enemies inside. |
| **Required Weapon Classes**: | Maces, Axes |
| **Can Modify** | Power Strike |
| **Effects**: | Adds a sphere shaped area of effect to certain melee hit abilities. Damage of modified abilities is increased by {0.9 to 1.25} |

| | |
| --- | --- |
| **Ability Name**: | Projectile Fan Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a projectile ability to fire multiple projectiles in a fan. |
| **Required Weapon Classes**: | Bows, Wands, Wizard Staffs |
| **Can Modify** | Power Shot, Magic Bolt |
| **Effects**: | Fires {3 to 13} projectile in a fan in front of the user. One projectile can only hit one enemy. Damage of modified abilities is increased by {0.85 to 1.1} |

| | |
| --- | --- |
| **Ability Name**: | Projectile Drill Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a projectile ability to pierce enemies until it reaches max range. |
| **Required Weapon Classes**: | Crossbows |
| **Can Modify** | Power Shot |
| **Effects**: | Fires a projectile in a line which pierces and deals damage to all enemies hit until it reaches max range. Damage of modified abilities is increased by {0.9 to 1.25} |

| | |
| --- | --- |
| **Ability Name**: | Melee Blind Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a melee ability to give it a chance to blind enemies on hit. Blinded enemies move in random directions and attack in random directions. |
| **Required Weapon Classes**: | Swords, Axes, Maces |
| **Can Modify** | Power Strike |
| **Effects**: | Modified ability can blind enemies on hit. Blind chance: {20 to 40}%. Blind duration {2 to 4}s |

| | |
| --- | --- |
| **Ability Name**: | Non-Melee Blind Modifier |
| **Type**: | Ability Modifier |
| **Description**: | Modifies a non-melee ability to give it a chance to blind enemies on hit. Blinded enemies move in random directions and attack in random directions. |
| **Required Weapon Classes**: | Wands, Wizard Staffs, Bows, Crossbows |
| **Can Modify** | Power Shot, Magic Bolt |
| **Effects**: | Modified ability can blind enemies on hit. Blind chance: {10 to 20}%. Blind duration {1 to 2.5}s |