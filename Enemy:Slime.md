# Overview

The slime is a basic enemy that comes in several sizes. With the exception of the small slime, a slime will split into two smaller slimes when killed. When facing several larger slimes at once, this can easily become overwhelming if you attack recklessly.

## Base Stats

| Type   | Damage | Health | Defense | Speed       | Value | Modifiers                 |
|--------|--------|--------|---------|-------------|-------|---------------------------|
| Large  | 2 DMG  | 6 HP   | 0       | 0.5 tiles/s | 4     | Splits (2x Medium Slimes) |
| Medium | 1 DMG  | 3 HP   | 0       | 1 tiles/s   | 2     | Splits (2x Small Slimes)  |
| Small  | 1 DMG  | 1 HP   | 0       | 2 tiles/s   | 1     | None                      |

# Behaviors

## Movement

Slimes must see the player in order to detect them. Slimes cannot see through some obstacles. When idle, slimes will randomly wander around the room at a quarter of their normal movement speed. When able to see the player, slimes navigate around obstacles and move towards the player's position. Large slimes can move through obstacles [*tentatively*]. Upon losing sight of the player, slimes will move to the last position the player was spotted at, then become idle if they cannot see the player from that position.

## Attacks

### On Touch

| Damage    | Range   |
|-----------|---------|
| 1x damage | 0 tiles |

If the slime touches the player (via walking into them/being walked into), deal damage. While the slime is in contact with the player, it will not move.

## Special

Upon death, slimes will split into two slimes one size smaller than it. Sizes are ordered as follows (Large -> Medium -> Small). When splitting, slimes do not drop pickups. If a slime is the smallest size (small), they die as usual and can drop pickups.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]