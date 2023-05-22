# Overview

The goblin is a basic enemy with a ranged attack and is one of the easier enemies the player faces. Though it's projectiles can make fighting them difficult if the player doesn't have any ranged attack cards, it is quite easy to fight at range.

## Base Stats

| Type   | Damage | Health | Defense | Speed       | Value | Modifiers |
|--------|--------|--------|---------|-------------|-------|-----------|
| Basic  | 1 DMG  | 2 HP   | 0       | 1.5 tiles/s | 1     | None      |

# Behaviors

Goblins randomly walk through the level until they see the player, at which point they will throw spears projectiles at the player until the player moves out of a clear line (i.e. if the player moves behind cover such that the goblin can't hit them with a spear). The goblin will then move to the last position of the player where the goblin was attacking them. If there isn't a clear line to the player from that position, the goblin will return to randomly walking around the room.

## Movement

Goblins walk randomly around the room, picking a random open tile (preferably ones that are far away from the goblin in order to encourage them to move around a wider range of the room) that can be pathed to from the goblin's current position and pathing to it, then picking another random tile once that tile is reached. Encountering the player within 4 tiles will cause the goblin to override their current path and change the to attack mode, where they repeatedly try to create a clear path for their spear projectiles to hit the player and attack if there exists such a path. If the player moves out of range or to a position where there isn't a clear line of attack, the goblin will try path to the last position of the player where there last was a clear line of attack. If there isn't a clear line to the player from that position, the goblin will return to it's wandering mode.

## Attacks

### Spear Throw

| Damage    | Range   | Projectile Initial Velocity | Projectile Acceleration | Projectile Lifetime | Cooldown |
|-----------|---------|-----------------------------|-------------------------|---------------------|----------|
| 1x        | 4 tiles | 3 tiles/s                   | 0 tiles/s^2             | 1.33s               | 1s       |

The goblin will throw a spear projectile forward that damages the player if it hits them. They will throw a spear every second when there is a clear path to hit the player from their current position.

### On Touch

| Damage    | Range   |
|-----------|---------|
| 1x        | 0 tiles |

If the goblin touches the player (by being walked into or walking into the player), deal damage.

## Special

The goblin has no special behaviors.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]