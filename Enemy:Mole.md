# Overview

The mole is an enemy that can dig underneath rooms and will pop up to attack the player. They cannot be attacked while underground, so the player must aim to attack them when they are above the ground.

## Base Stats

| Type   | Damage | Health | Defense | Speed                            | Value | Modifiers |
|--------|--------|--------|---------|----------------------------------|-------|-----------|
| Basic  | 2 DMG  | 12 HP  | 0       | 0 (surface), 5 tiles/s (digging) | 2     | None      |

# Behaviors

## Movement

Moles cannot move while on the surface. Moles can only move by using their dig ability. They do not directly move towards the player, but rather move around at random and will attack the player if they ever enter the mole's attack range while they are on the surface.

## Attacks

### Rock Throw

| Damage    | Range   | Projectile Initial Velocity | Projectile Acceleration | Limit |
|-----------|---------|-----------------------------|-------------------------|-------|
| 1x        | 4 tiles | 8 tiles/s                   | 0 tiles/s^2             | 1/dig |

When on the surface and the player is within range (even if they are behind an obstacle), the mole will throw a rock projectile at the player. It has no special properties, breaks on contact with obstacles or the player, and deals damage on hit if hitting the player.

### On Touch

| Damage    | Range   |
|-----------|---------|
| 1x        | 0 tiles |

If the mole touches the player (by being walked into or emerging from a dig beneath the player), deal damage. 

## Special

### Dig

| Duration | Cooldown |
|----------|----------|
| 3s       | 3s       |

Moles can dig underground, becoming intangible for the duration of the ability. While digging, moles create a particle effect on the surface that shows where they are moving. Though the dig ability has a duration, it will not complete until the mole is in a position where it can safely emerge (i.e. no indestructible obstacles are above it). Moles are unable to cross pits, water, lava, and other pit-based obstacles while digging.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]