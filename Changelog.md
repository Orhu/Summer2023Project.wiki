# Changelog

All notable changes between builds will be documented here.

## Things done for next build

- Updated visuals on slash, icicle spray, lightning, bubble, poison blade, mana bullet, and ball lightning
- Updated visuals on coin pickup items
- Swapped $ in Gold counter in UI for a picture of a coin
- Fixed weird lighting on floors

## v0.2.0 - 2023-07-18

Playtesting build to be deployed to external playtesters.

### Cards
- The structure of cards have received a major visual overhaul.

- The following cards have been added (though are currently inaccessible in-game): Explosion, Stagger, Black Hole, Acid Spit, Asteroid Rain, 

- The following changes have been made to cards:
  - Slash:
    - Added shield/reflect immunity.
  - Shield Bash:
    - Added shield/reflect immunity.
  - Lightning:
    - Chord Effect: +Cast lightning on destroy --> +20% Homing Weight, +1s Homing Time
  - Mystical Shield:
    - Added shield/reflect immunity.
  - Thorn Swarm:
    - Added shield/reflect immunity.
    - Added a slowed effect on player while attack is active.
    - Chord Effect: ~~+2 tiles knockback~~ --> +Thorns (5s)
  - Ball Lightning:
    - Added a charge time before spell is cast (1.1s)
    - Added chord effect: +Create lightning on hit (applied to first projectile only if dmg != 0)
  - Plague Cloud:
    - Added shield/reflect immunity.
  - Insect Swarm:
    - Major rework. Now creates several small orbiting flies that repeatedly damage enemies they come into contact with.
    - Added shield/reflect immunity.
    - Added a charge time before spell is cast (1s)
    - Duplicate Chord Effect: ~~Homing Weight +25%, Initial Velocity +2 tiles/s~~ --> Damage x2, Initial Velocity +2 tiles/s
  - Fire Breath:
    - Added a charge time before spell is cast (1.5s)
    - Chord effect: ~~+Burn (1x), +Flowing on Player~~ --> +Repeatedly fire projectiles that apply burn (only on first 3 projectiles)
  - Burning Air:
    - Added shield/reflect immunity.
  - Spectral Arrow:
    - Chord effect: ~~+20% Homing Weight, +1s Homing~~ -> +Phantasmal
  - Echoing Shout: 
    - Added a region around the player that appears briefly after casting and applies a new panicked status effect on hit, causing enemies to move in the opposite direction their behavior tells them to.
    - Chord Effect: ~~+1 Pierce Count, x1.25 Projectile Scale~~ --> +Panic (1x)
  - Smite:
    - Added reflect immunity.
    - Attack now automatically targets a random enemy in the room.
    - Projectile Lifetime: ~~0.01s~~ --> 0.32s
  - Shatterbone:
    - Chord effect no longer applies on projectiles with 0 damage
  - Icy Blast: 
    - Added a charge time before spell is cast (1.5s)
    - Added a slowed effect on player while attack is active.
  - Haze:
    - Added shield/reflect immunity.
  - Wave Crash: 
    - Added shield/reflect immunity.
    - Damage: ~~8 DMG~~ --> 1 DMG
  - Escape Velocity:
    - Added shield/reflect immunity while orbiting player.
  - Polymorph:
    - Added reflect immunity.
    - Chord effect is now limited to be applied one time and only by the first projectile fired by an attack.
  - Whirlpool:
    - Added shield/reflect immunity.
    - Added a charge time before spell is cast (1.5s).
    - Added a slowed effect on player while attack is active.
    - No longer follows the mouse and instead travels in a straight line.
  - Freezing Wind:
    - Added shield/reflect immunity.

- Several cards have received visual and audio updates.

- Several cards have received new runes (no more writing the name in a circle!).

### Other Changes
- Removed (almost) all dependencies on precise mouse position, allowing for easier implementation of controller support in future versions.

### Bugs
- Fixed a bug causing PlayAction modifiers containing ApplyStatusEffect actions to apply status effects to the attack's projectile instead of the player.
- Fixed aim direction causing various projectiles to be oriented incorrectly.
- Fixed incorrectly-sized sprite on Plague Cloud's projectile.

## v0.1.0 - 2023-07-05

Initial build of the project created for internal playtesting. All work done up until this point is reflected in this build, including implementation of the player, cards, enemies, floor generation, UI, etc. Significant items added in this build include 44 cards, 4 boons, 5 enemy types, 1 boss, 15 room templates, and 1 shop type. Currently, one floor of the dungeon (about 1/4th of a complete run of the game) is present in the build. A more detailed breakdown of all items is included in the sections below.

### Cards
The following cards have been added: Slash, Shield Bash, Fireball, Icicle Spray, Lightning, Bubble, Mystical Shield, Thorn Swarm, Poison Blade, Bomb, Mana Bullet, Ball Lightning, Plague Cloud, Insect Swarm, Conjure Familiar, Fire Breath, Burning Air, Spectral Arrow, Echoing Shout, Wildfire, Boulder Lob, Smite, Shatterbone, Icy Blast, Haze, Wave Crash, Cursed Skull, Escape Velocity, Polymorph, Whirlpool, Freezing Wind, Bolt of Light, Plasma, Waterspout, Seedlings, Sludgeball, Judgement, Bolt of Night, Gamma Burst, Eviscerate, Winter, Leeching Touch, Pestilence, Clusterbomb.

### Boons
Boons for Max Health, Attack strength (damage), Movement Speed, and Cooldown Reduction have been added to the game. 

### Enemies
The following enemies have been added: Goblin Alchemist, Goblin Bowler, Goblin Miner, Goblin Spear Thrower, Goblin Trapper.

### Bosses
The first floor boss, Cauldron of Desire, has been added to the game.

### Misc.
- 15 basic room templates for the first floor have been added to the game.
- One shop type (Raccoon's Shop) has been added to the game.