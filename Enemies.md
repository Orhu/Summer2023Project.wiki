[Enemy Tuning Value Spreadsheet](https://docs.google.com/spreadsheets/d/1LdfFcHdX4XwGDJ0AVbi1oo7ZTBRwZySdYZ8WrfxC_w0/edit#gid=1832404263) (Please do not edit this spreadsheet without checking in first)

# Mechanics

## General

Enemies are AI-controlled entities that the player aims to kill in order to clear the dungeon's various rooms. Enemies each have their own behaviors and stats. Enemies come in two classes: basic enemies and bosses. Basic enemies spawn in rooms and aren't very difficult to defeat, while bosses are major enemies that guard the end of each floor (as well as some other places) and are a much larger challenge than other enemies. When they are killed, enemies can drop pickups like gold or healing items, but are not guaranteed to do so.

Enemies also have base stats. These stats are damage (measured in HP lost on hit, multiplied by some value for different attacks), health (measured in HP), defense (measured in points, modifies incoming damage based on a multiplier (1 defense = -10% to incoming damage), speed (measured in tiles/second), and value (see [Generation](https://github.com/Orhu/Summer2023Project/wiki/Enemies#generation)).

## Behaviors

Each enemy has three basic AI behaviors: a movement behavior which defines how they move around rooms, an attack behavior, which defines how they attack the player, and sometimes may have a special behavior that defines certain special behaviors of the enemy (i.e. a slime dividing into two smaller slimes on death). These are outlined for each enemy in greater detail in their article.

Bosses have a much more complex set of behaviors than regular enemies, with each being very distinct from one another, giving them their own special identities. Like with regular enemies, these behaviors are explored in detail in each boss' article.

## Generation

When generating rooms, enemies are spawned in at set positions (or where there is open space if there are an extremely large number of enemies in a room). Enemies are selected at random using a ticket system, where for each enemy card in the dungeon deck, a ticket is added to a list, which then is randomly selected from to pick enemies to spawn in the room.

Each enemy has a value tied to it that determines the cost to spawn that enemy. Each room has a max cost, which determines the maximum total cost of enemies it can spawn. For example, a room with a max cost of 6 can spawn 6 1-value skeleton enemies or 3 2-value slime enemies, or any combination of those such that it adds up to 6. In the case where there are no enemies that can be spawned, but the max cost of the room is not met, spawning stops at the below max cost\*.

\* *For example, say a room has a cost of 6 and the dungeon deck has enemies of values 2 and 3. If we randomly pick one of each enemy, we have a total cost of 5, but cannot spawn another enemy without exceeding the max cost of the room. In this case, we should just stop spawning enemies (even though we could have selected enemies in such a way that we met the max cost of the room).*

# Enemy List

Below is a list of enemies organized by class. Each enemy has its own page where its behavior (as well as behaviors inherited from other enemies) are outlined.

## Basic Enemies

* [Bat](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Bat)
* [Fire Imp](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Fire-Imp)
* [Mole](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Mole)
* [Seal](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Seal)
* [Skeleton](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Skeleton)
* [Slime](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Slime)
* [Sorcerer](https://github.com/Orhu/Summer2023Project/wiki/Enemy:Sorcerer)

## Bosses

Tentative Ideas

* Token Master (spawns minions, themed after token cards (like in MTG))
* The Tarot Reader (Themed after tarot cards)

* Casino/Playing Card Themed Boss
* Chess Boss
* Werewolf themed boss
* Sorry, Uno, Guess Who, Monopoly (chance/property cards)
* Pictionary (they draw the card pictures and you have to use the corresponding card before they finish to counter their attack)

* The Dungeon Master (Final Boss)