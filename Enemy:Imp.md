# Overview

The imp is a flying enemy that shoots burning fireballs at the player. They will try to move to a position 2-4 tiles away from the player and shoot fireballs at them. They do not move around constantly, though, giving the player some opportunities to attack.

## Base Stats

| Type   | Damage | Health | Defense | Speed       | Value | Modifiers |
|--------|--------|--------|---------|-------------|-------|-----------|
| Basic  | 1 DMG  | 6 HP   | 0       | 6 tiles/s   | 3     | Flying    |

Flying: Can move through obstacles and does not trigger ground-based traps.

# Behaviors

## Movement

Imps will fly towards the player when they enter the room then try and line up clear shots to shoot a fireball at the player. Once they fire a fireball, they will land and stay in place for 5 seconds, allowing the player to get close and attack. When not landed, they are able to very quickly move around and stay out of range of the player at all times, so the player needs to wait for the imp to attack before trying to rush in and attack it.

Imps will only attack when in an "attacking position" 4 tiles from the player. When not in this position, the imp will try and move to this position before attacking. If being pushed against a wall, imps will move to another position 4 tiles from the player.

Imps should move fast enough that it appears as though they are snapping to positions rather than moving to them.

Note: Imps do not deal contact damage.

## Attacks

### Fireball

| Damage    | Modifiers | Range   | Projectile Initial Velocity | Projectile Acceleration | Cooldown | Exhaust Time |
|-----------|-----------|---------|-----------------------------|-------------------------|----------|--------------|
| 1x        | Ignites   | ∞ tiles | 4 tiles/s                   | 0 tiles/s^2             | 5s       | 5s           |

Fires an igniting fireball at the player whenever this attack is off cooldown and the imp is in attacking position. After firing, the imp will land and rest (exhaust time) for 5 seconds and are unable to move and take double damage. This gives the player an opportunity to attack safely.

This attack has the same behavior as the fireball card and will only damage the first thing it hits (i.e. if it hits an obstacle, the fireball will fizzle) (does not hit enemies).

## Special

The imp has no special behaviors.

## Graphical representation of AI behavior

[Insert decision tree diagram here]

# Sprite Gallery

[Insert sprites and animations here]