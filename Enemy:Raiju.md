# Overview

The Raiju (Thunder Beast) is a legendary enemy that has a devastating lightning attack, punishing anything that comes within it's attack range. Players will have to use long=ranged attacks to defeat the Raiju, as stepping into the Raiju's range will result in a speedy death.

## Base Stats

| Type   | Damage | Health | Defense | Speed       | Value | Modifiers |
|--------|--------|--------|---------|-------------|-------|-----------|
| Basic  | 2 DMG  | 24 HP  | 0       | 2.5 tiles/s | 7     | Legendary |

# Behaviors

## Movement

The Raiju randomly wanders around the room and will not directly interact with the player. When the player enters the range of lightning field, the Raiju will repeatedly damage the player until they leave it's range.

## Attacks

### Lightning Field

| Damage    | Range   | Projectile Homing | Projectile Velocity | Projectile Acceleration | Projectile Lifetime | Cooldown |
|-----------|---------|-------------------|---------------------|-------------------------|---------------------|----------|
| 1x        | 3 tiles | 0.05s, 100%       | 999 tiles/s         | 0 tiles/s^2 (None)      | 0.05s               | 0.25s    |

When within range, the player will repeatedly be attacked by lightning projectiles. These attacks will likely hit more often than the player can be damaged by them.

## Special

The Raiju is a legendary enemy, so if it is spawned, it will be the only legendary enemy that spawns in its room.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]