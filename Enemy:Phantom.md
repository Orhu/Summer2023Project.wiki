# Overview

The phantom is an enemy that moves by teleporting around the room and attacking the player by teleporting next to them. The player will need to either wait for the phantom to attack them and quickly counter attack, or attempt reach the phantom wherever they teleport to.

## Base Stats

| Type   | Damage | Health | Defense | Speed     | Value | Modifiers |
|--------|--------|--------|---------|-----------|-------|-----------|
| Basic  | 1 DMG  | 2 HP   | 0       | 0 tiles/s | 2     | None      |

# Behaviors

## Movement

The phantom is unable to move without teleporting. When teleporting without attacking, the phantom will teleport as far away from the player as possible. When teleporting to attack, the phantom will teleport to an open position next to the player and attempt to attack them. If the player hits the phantom before they can attack, the attack is cancelled and the phantom is briefly stunned.

Note: Phantoms do not deal on-touch damage and can be walked through.

## Attacks

### Hex

| Damage    | Range        | Cooldown |
|-----------|--------------|----------|
| 1x        | 1 tile, spot | 9s       |

[Description]

## Special

### Teleport



## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]