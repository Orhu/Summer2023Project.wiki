[Enemy Tuning Value Spreadsheet](https://docs.google.com/spreadsheets/d/1LdfFcHdX4XwGDJ0AVbi1oo7ZTBRwZySdYZ8WrfxC_w0/edit#gid=1832404263) (Please do not edit this spreadsheet without checking in first)

[Enemy Internal Design Guidelines](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Internal-Design-Guidelines)

# Mechanics

## General

Enemies are AI-controlled entities that the player aims to kill in order to clear the dungeon's various rooms. Enemies each have their own behaviors and stats. Enemies come in three classes: basic enemies, legendary enemies, and bosses. Basic enemies spawn in rooms and aren't very difficult to defeat. Legendary enemies (a.k.a. Minibosses) are high-difficulty enemies that are challenging to defeat, and only spawn in special rooms starting on the second floor. Bosses are major enemies that guard the end of each floor (as well as some other places) and are a much larger challenge than other enemies. When they are killed, enemies can drop pickups like gold or healing items, but are not guaranteed to do so.

Enemies also have base stats. These stats are damage, health, and speed. These stats increase as the player progresses through the dungeon. Enemies also have unique behaviors and, in some cases, special mechanics that influence how they should be approached.

## Behaviors

**Please consult the [Enemy Internal Design Guidelines](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Internal-Design-Guidelines) page for a technical description of enemy behaviors.**

Each enemy utilizes a state machine to control its logic. This means that all enemies will have various states (i.e. chasing the player, attacking the player, idling), each with behaviors and actions depending on the enemy type. Additionally, some enemies may have other special behaviors that are not related to their logic. For example, the slime has the ability to divide into two smaller slimes on death. 

All of these behaviors will be outlined in greater detail in each enemy's article.

Bosses have a much more complex set of behaviors than regular enemies, with each being very distinct from one another, giving them their own special identities. Like with regular enemies, these behaviors are explored in detail in each boss' article. 

# Enemy List
Below is a list of enemies organized by family. Each enemy has its own page where its behavior (as well as behaviors inherited from other enemies) are outlined.
_Note: Links will be inserted as enemy wiki pages are created. If there is a missing link, and you are looking for info on that particular enemy, please reach out to Zak for the latest status._

## Enemies
Room Controllers are the final enemy in each category's list. For example, Melee's Room Controller is the Reflect Melee enemy.
### Melee
_Gap-closers who want to get up close and personal. Use a basic slash-style attack, not on touch. Knockback is half as effective._
* Basic Melee (name WIP)
* Thorny Melee (name WIP) (same as basic melee but goes for on touch damage)
* Orbital Shield Melee (name WIP) (summons an orbital shield every X seconds that blocks projectiles. Should be enough to be difficult to break from afar without being irritating to play against. Also, the slash/orbital should behave such that the slash can be hit without the player being destroyed by the orbitals)
* Directional Shield Melee (name WIP) (directional shield that always faces forward, blocks X projectiles before shattering; if possible, should instantly break via slash or other shield-immune projectiles, otherwise simply travelling through the shield works too)
* Reflect Melee (name WIP) (has a large reflect shape surrounding it, forcing the player to get inside in order to attack)

### Wandering Ranged
_Mind their own business and wander, but throw projectiles when the player gets too close._
* Spear Thrower (shoots a basic spear projectile)
* Bowler (shoots a long-life bowling ball that knocks back anything in its path)
* Homing Wandering Ranged (name WIP) (shoots a weakly homing projectile)
* Shotgun Wandering Ranged (name WIP) (shoots a shotgun blast that can be quite threatening if ignored)

### Targeted Ranged
_Try to achieve line of sight for attacks, but run away if the player gets too close._
* Basic Targeted Ranged (name WIP) (shoots a rock, spear, or other basic projectile)
* Burn Targeted Ranged (name WIP) (shoots a burn basic projectile)
* Freezing Targeted Ranged (name WIP) (shoots a freezing/slowing basic projectile)
* Random Projectile Targeted Ranged (name WIP) (selects a random projectile from many possibilities)

### Teleporter
_Able to deny the player standing still by denying a position they were recently in, forcing the player to move. Immune to knockback._
* Basic Miner (name WIP) (throws basic rock projectile)
* Basic Teleporter (name WIP) (same as miner but instead of burrowing and moving to a location, simply has a flat blink duration before it teleports to its desired location)
* Sleepy Miner (name WIP) (~3 random direction small bubbles that bounce once or twice)
* Dynamite Miner (name WIP) (throws slow-moving dynamite sticks that explode on impact)

### Swarmer
_Trades movement speed for health (and vice versa), tries to close in on player and deal on touch damage_
* Medium Slime
* Small Slime
* Bat
* Large Slime

### Pest
_Doesn't care about the player. Freely wanders the room, providing a pseudo-environmental hazard_
* Rat
* Fly (name WIP)
* Termite (name WIP)
* Termite Queen (name WIP) (summons a Termite every X seconds)

### Trapper
_Places environmental traps that take a while to lay. Runs away when the player gets too close_
* Bear Trapper (name WIP)
* Caltrops/Spike Trapper (name WIP)
* Reflect Trapper (name WIP) (places 1x1 reflect shapes)
* Engineer Trapper (name WIP) (places small turrets)

### Area Denial
_Behave the same as Targeted Ranged but have powerful area denial attacks_
* Hush Alchemist (name WIP)
* Chilly/Cobweb Alchemist (name WIP)
* Ghost Pepper Alchemist (name WIP)
* Master Brewer (name WIP)

### Support
_Behave the same as Targeted Ranged but attack their allies instead. Stands still while firing an attack, or directly buffing an ally. Runs away if player gets too close_
* Cleansing Alchemist (name WIP)
* Flowing Alchemist (name WIP)
* Orbital Shield Support (name WIP)
* Berserker Support (name WIP) (gives temporary movespeed, regen, and damage buff)

## Enemies (Outdated)
### [Goblins](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Family:Goblins)
* Legendary: Goblin King
* [Spear Thrower](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Spear-Thrower)
* [Miner](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Miner)
* [Alchemist](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Alchemist)
* [Bowler](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Bowler)
* [Trapper](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Trapper)

### [Sewer Dwellers](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Family:-Sewer-Dwellers)
* Legendary: Sludge Monster
* [Large Slime](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Large-Slime)
* [Medium Slime](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Medium-Slime)
* [Small Slime](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Small-Slime)
* [Rat](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Rat)
* [Bat](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Bat)

### [Skeletons](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Family:-Skeletons)
* Legendary: Reaper
* [Spiky Skeleton](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Spiky-Skeleton)
* [Bloody Skeleton](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Bloody-Skeleton)
* [Soulbound Skeleton](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Soulbound-Skeleton)
* Skeleton Archer
* [Skeleton Soul Collector](https://github.com/Orhu/Summer2023Project/wiki/Enemy:-Skeleton-Soul-Collector)

### [Cosmic Cultists](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Family:-Cosmic-Cultists)
* Legendary: Cosmic Beast
* Phantom Mage
* Moon Cultist
* Sun Cultist
* Unstable Vessel

### Winter Wonderland
* Legendary: WIP
* Troll
* Snow Lizard

### Devils
* Legendary: WIP
* Imp

## Floor Bosses
* [Cauldron of Desire](https://github.com/Orhu/Summer2023Project/wiki/Floor-Boss:-Cauldron-of-Desire) (name WIP) (Floor 1 Boss)
* [The Lost Creature](https://github.com/Orhu/Summer2023Project/wiki/Floor-Boss:-The-Lost-Creature) (Floor 2 Boss)
* [Hero of Black Petals](https://github.com/Orhu/Summer2023Project/wiki/Floor-Boss:-Hero-of-Black-Petals) (Floor 3 Boss)
* [The Cardificer](https://github.com/Orhu/Summer2023Project/wiki/Final-Boss:-The-Cardificer) (Final Boss)

# Tentative Ideas
* [Master of Minions](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Master-of-Minions)
* Token Master (spawns minions, themed after token cards (like in MTG))
* Fortune Teller/The Tarot Reader (Themed after tarot cards)
* Casino/Playing Card Themed Boss
* Chess Boss
* Mafia/Werewolf themed boss (social deduction)
* Sorry, Uno, Guess Who, Monopoly (chance/property cards)
* Pictionary (they draw the card pictures and you have to use the corresponding card before they finish to counter their attack)