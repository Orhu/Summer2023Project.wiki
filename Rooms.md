# Mechanics

## General

Each floor of the dungeon is divided up into rooms. Each room is has a *type* (such as boss room, treasure room, normal room, etc.) which determines what is generated within the room. By default, there is one treasure room, one boss room, and one starting room (the room where the player starts) per floor, each connected by anywhere from 8 to 20 normal rooms depending on the floor. 

Each room that contains enemies has a clear reward that appears after all enemies in the room are defeated. These rewards can be pickups like gold or healing items, booster packs that give the player a new card for their deck, or in extremely rare cases, sideboard cards. Rooms with higher difficulty have better clear rewards.

## Room Types

### Normal Rooms

Normal rooms are standard rooms that fill in the gaps between special rooms. Each normal room has a *max cost* tied to it, which determines the maximum total value of all the enemies in the room. Rooms with higher max cost have greater clear rewards. For more information on how spawning enemies works, please see the [Enemies](https://github.com/Orhu/Summer2023Project/wiki/Enemies#generation) article.

The layout of normal rooms are determined by randomly selecting from a set of valid preconstructed templates. Valid templates are those which only use obstacles that are in the dungeon deck. Once a template is used on a floor, it is removed from the valid templates list, and will only be repeated once the list has been emptied (think of it like shuffling template cards back into a deck once the deck runs out).

When entering a normal room, the player will be locked into the room until they have cleared it. Once they have, all unlocked doors will be opened.

### Treasure Rooms

Treasure Rooms are special rooms that contain a sideboard card and two booster packs (selection of three cards the player can pick card one from). In order to get some of these cards (most likely the sideboard card) the player may need to use a key or some similar item. By default, only one treasure room will appear on each floor, but cards may add more treasure rooms to each floor.

### Shops

Shops are special rooms where the player can spend gold they collect throughout the dungeon to buy cards, sideboard cards, and pickup items. Shops do not appear naturally in the dungeon, however there will always be a shop that spawns on the second floor after the boss room.

### Boss Rooms

Boss Rooms are special rooms that spawn once per floor. Boss rooms contain the floor boss and guard the entrance to the next floor of the dungeon. When the player defeats the boss, a few guaranteed pickups spawn, including a sideboard booster pack (the player can pick one of three cards), two card booster packs, and whatever drops spawn from the boss.

After the Boss Room is another room with the entrance to the next floor, a special card removal device which removes cards from the player's deck in exchange for gold, and (on the second floor only) an entrance to a shop.

### Starting Rooms

Starting Rooms are special rooms that mark the entrance to the floor. They are placed in locations with the maximum amount of adjoining rooms and do not spawn enemies or items, and contain no obstacles. Otherwise, they are normal rooms.