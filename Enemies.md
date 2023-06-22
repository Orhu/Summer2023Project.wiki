[Enemy Tuning Value Spreadsheet](https://docs.google.com/spreadsheets/d/1LdfFcHdX4XwGDJ0AVbi1oo7ZTBRwZySdYZ8WrfxC_w0/edit#gid=1832404263) (Please do not edit this spreadsheet without checking in first)

[Enemy Internal Design Guidelines](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Internal-Design-Guidelines)

# Mechanics

## General

Enemies are AI-controlled entities that the player aims to kill in order to clear the dungeon's various rooms. Enemies each have their own behaviors and stats. Enemies come in three classes: basic enemies, legendary enemies, and bosses. Basic enemies spawn in rooms and aren't very difficult to defeat. Legendary enemies (a.k.a. Minibosses) are high-difficulty enemies that are challenging to defeat, and only spawn in special rooms starting on the second floor. Bosses are major enemies that guard the end of each floor (as well as some other places) and are a much larger challenge than other enemies. When they are killed, enemies can drop pickups like gold or healing items, but are not guaranteed to do so.

Enemies also have base stats. These stats are damage (measured in DMG (HP lost on hit), multiplied by some value based on the player's progress through the dungeon), health (measured in HP), and speed (measured in tiles/second). Enemies also have unique behaviors and, in some cases, special mechanics that influence how they should be approached.

## Behaviors

**This is likely not accurate, please consult the [Enemy Internal Design Guidelines](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Internal-Design-Guidelines) page for a technical description of enemy behaviors.**

Each enemy has three basic AI behaviors: a movement behavior which defines how they move around rooms, an attack behavior, which defines how they attack the player, and sometimes may have a special behavior that defines certain special behaviors of the enemy (i.e. a slime dividing into two smaller slimes on death). These are outlined for each enemy in greater detail in their article.

Bosses have a much more complex set of behaviors than regular enemies, with each being very distinct from one another, giving them their own special identities. Like with regular enemies, these behaviors are explored in detail in each boss' article. 

# Enemy List

**AS OF ZAK TAKING OVER ENEMY DESIGN, THIS LIST IS NO LONGER ACCURATE. PLEASE REACH OUT TO ZAK FOR MORE INFO ON CURRENT ENEMIES AND THEIR DESIGNS.**

Below is a list of enemies organized by class. Each enemy has its own page where its behavior (as well as behaviors inherited from other enemies) are outlined.

## Basic Enemies

* [Bat](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Bat)
* [Goblin](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Goblin)
* [Imp](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Imp)
* [Mole](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Mole)
* [Seal](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Seal)
* [Skeleton](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Skeleton)
* [Slime](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Slime)
* [Phantom](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Phantom)
* [Troll](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Troll)
* [Rat](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Rat)

## Legendary Enemies
* [Thunder Beast](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Raiju)

## Bosses

* [Master of Minions](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Master-of-Minions)

Tentative Ideas

* Token Master (spawns minions, themed after token cards (like in MTG))
* The Tarot Reader (Themed after tarot cards)

* Casino/Playing Card Themed Boss
* Chess Boss
* Werewolf themed boss
* Sorry, Uno, Guess Who, Monopoly (chance/property cards)
* Pictionary (they draw the card pictures and you have to use the corresponding card before they finish to counter their attack)

* The Dungeon Master (Final Boss)