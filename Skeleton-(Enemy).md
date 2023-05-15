# Overview

Skeletons are the most basic of basic enemies in the game. They move towards the player, do one basic slashing attack, and die in a few hits. Due to their low value, they are inexpensive to spawn, making it possible for them to spawn in large groups that can overwhelm an unprepared adventurer.

## Base Stats

| Type  | Damage | Health | Defense | Speed     | Value |
|-------|--------|--------|---------|-----------|-------|
| Basic | 1 HP   | 2 HP   | 0       | 1 tiles/s | 1     |

# Behaviors

## Movement

Skeletons always know the player's position, even if they cannot see the player. Skeletons navigate around obstacles and move as directly as they can towards the player. If the player moves somewhere the skeleton cannot reach, the skeleton will constantly move as close to the player as possible. If the skeleton is not able to reach the player when it spawns in, it will enter an idle state and not move until there is some way for it to reach the player.

## Attacks

### Strike

| Damage    | Range  | Attack Arc | Cooldown |
|-----------|--------|------------|----------|
| 1x damage | 1 tile | 120°       | 3s       |

When within range and there are no obstacles between the skeleton and the player, the skeleton will exec

## Special

The skeleton has no special behaviors

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]