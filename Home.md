# pygame Top-down Shooter Game Engine Wiki


This wiki provides detailed information about the game's components and how to modify them.

## Quick Links
- [Game Components](./Game-Components)
- [Weapons System](./Weapons-System)
- [Enemy System](./Enemy-System)
- [Upgrade System](./Upgrade-System)
- [Constants & Configuration](./Constants)

Home.md
# Game Components

## Core Classes
- **Player**: Main player class handling movement, shooting, and health
- **Camera**: Handles viewport and screen scrolling
- **Projectile**: Manages bullet behavior and collision
- **Zombie**: Enemy class with pathfinding and behavior
- **BloodParticle**: Visual effects for damage
- **MuzzleFlash**: Weapon firing effects
- **FloatingText**: Damage numbers and notifications

## How to Modify

### Adding New Player Features
```python
class Player(pygame.sprite.Sprite):
    def __init__(self, x, y):
        # Add new attributes here
        self.new_feature = value

Game-Components.md

```markdown:Weapons-System.md
# Weapons System

## Weapon Categories
- Pistols
- SMGs
- Rifles
- Bolt Action
- Assault Rifles
- LMGs
- Shotguns
- Launchers

## Adding New Weapons
```python
new_weapon = Weapon(
    name="New Weapon",
    projectile_speed=20,
    fire_rate=200,
    damage=24,
    spread_angle=0.080,
    ammo=15,
    reload_time=1900,
    penetration=1,
    locked=True
)

Weapon Properties
projectile_speed: Bullet velocity
fire_rate: Milliseconds between shots
damage: Base damage per hit
spread_angle: Accuracy cone
ammo: Magazine capacity
reload_time: Milliseconds to reload
penetration: Number of enemies bullet can pass through

```markdown:Enemy-System.md
# Enemy System

## Zombie Classes
Each zombie class has unique health and speed values:
```python
ZombieClass.a = {'HEALTH': 50, 'SPEED': 1.0}
ZombieClass.b = {'HEALTH': 66, 'SPEED': 1.1}
# ... etc

Wave System
Waves are managed by the manage_waves() function:

Increases difficulty progressively
Spawns different zombie types
Controls spawn timing and locations
Adding New Enemy Types
Create new zombie class
Add zombie image
Update spawn system

```markdown:Upgrade-System.md
# Upgrade System

## Available Upgrades
- HP +20%
- Bullet Speed +10%
- Bullet Damage +5%
- Reload Speed +5%
- Magazine Size +5%
- Fire Rate +5%
- Precision +5%
- XP Gain Increase
- Random Weapon Unlock

## Adding New Upgrades
1. Add to `upgrade_options` list
2. Implement in `apply_upgrade()` function

# Game Constants

## Core Settings
```python
constants = {
    'WIDTH': 1920,
    'HEIGHT': 1080,
    'FPS': 60,
    'PLAYER_SPEED': 0.7,
    'PLAYER_HEALTH': 7500,
    # ... etc
}

Constants.md
Modifying Constants
Edit values in constants dictionary
Adjust game balance through these settings
Color schemes can be modified here