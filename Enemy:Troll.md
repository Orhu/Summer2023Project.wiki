# Overview

The troll is a bulky enemy that cannot attack the player directly. Constantly sleeping, trolls will only attack indirectly by throwing bubble projectiles all over the room.

## Base Stats

| Type   | Damage | Health | Defense | Speed       | Value | Modifiers |
|--------|--------|--------|---------|-------------|-------|-----------|
| Basic  | 1 DMG  | 8 HP   | 0       | 0           | 2     | None      |

# Behaviors

Trolls will repeatedly use their Snore attack when it is off cooldown. They have no other behaviors.

## Movement

Trolls do not move.

## Attacks

### Snore

| Damage    | Number of Projectiles | Projectile Initial Velocity | Projectile Acceleration            | Projectile Lifetime | Projectile Modifiers | Cooldown |
|-----------|-----------------------|-----------------------------|------------------------------------|---------------------|----------------------|---------|
| 1x        | 3                     | 3 tiles/s                   | -3 tiles/s/s (min. vel. 0 tiles/s) | 5s                  | Bouncy               | 6s      |

Snore spawns three bubble projectiles that bounce off walls and gradually slow down throughout their lifetime (starting with a velocity of 3 tiles/s which decays to 0 tiles/s over the course of 1 second). Bubbles deal damage to the player if they make contact with them and do not affect enemies.

*Note: I am aware this is kind of a funky attack. I'd like to adjust the bubble card to do something similar, but will want to consult with Liam first.*

## Special

The troll has no special behaviors.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]