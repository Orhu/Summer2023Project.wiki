***WORK IN PROGRESS***

# Table of Contents

* [Game Concept](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#game-concept)
  * [Introduction](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#introduction)
  * [Design Pillars](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#design-pillars)
  * [Key Features](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#key-features)
* [Game Mechanics](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#game-mechanics)
  * [Core Gameplay](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#core-gameplay)
  * [Game Loops](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#game-loops)
  * [Gameplay Elements](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#gameplay-elements)
  * [Card Properties](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#card-properties)
  * [Enemy AI](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#enemy-ai)
  * [Controls](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#controls)
* [Interface](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#interface)
  * [HUD](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#hud)
* [Visuals](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#visuals)
  * [Overall Goals](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#overall-goals)
  * [Art Assets](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#art-assets)
* [Audio](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#audio)
  * [Overall Goals](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#overall-goals-1)
  * [Audio Assets](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#audio-assets)
* [Story](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#story)
* [Level Design](https://github.com/Orhu/Summer2023Project/wiki/Game-Design-Document#level-design)

***

# Game Concept

## Introduction

Project Card Crawler is a 3rd person top-down dungeon crawler/deck builder game. The player ventures into a dungeon to defeat the Dungeon Master, a monster with the power to change the very world around them. Within the dungeon, the player finds mysterious cards that grant them new powers, but also invoke the Dungeon Master's powers, changing the dungeon as they delve deeper within.

## Design Pillars

The Pillars of the games design are:

### Strategy

Players must strategically choose which cards to add to their deck, considering simultaneously the consequences taking it will have on their deck and how it will change what they face in the dungeon as they move forward.

### Learning through Experience

Players will become more familiar with the game's mechanics, it's cards, and the behavior of enemies as they play. By learning across several runs, players will get better at the game.

### Replayability

In each run, the player will unlock new cards, new dungeon aspects, and other new ways to interact with the game. These new things unlock new ways to interact with the game and create new strategies for players to try out, giving incentive to play the game several times rather than just trying to make it through once.

## Key Features

### Cards

Throughout a run, the player will build a deck composed of cards they gather. These cards have abilities tied to them that the player can use in combat, but whenever the player takes a card, they also affect the dungeon in some way, changing the types of enemies or hazards they'll see as well as altering the way the dungeon generates.

### Combat

The player will fight against enemies throughout the dungeon, using a MOBA-esque ability system that allows the player to play each card in their hand via the number keys on the keyboard. Combat is fast paced, so cards will be represented by unique icons that allow the player to easily understand what a card does without needing to read it's text. Players will also be moving around and dodging enemy attacks as they fight.

### The Dungeon

The dungeon is a multi-floor labyrinth of rooms full of cards, enemies, hazards, and bosses. The dungeons generation is influenced by the cards the player takes, allowing them to have a higher degree of control over the dungeon than other titles in the genre.

### Roguelike Meta Progression

Across runs, the player will unlock new things that they'll be able to use in future playthroughs. These unlockables will alter the way players interact with the game, giving them new ways to play and allowing them to build stronger decks in each run.

***

# Game Mechanics

## Core Gameplay

The core gameplay of this game will involve players exploring a procedurally generated dungeon, fighting enemies, and gathering cards to build a deck and augment the dungeon in ways that benefit them strategically. Additionally, players will be able to unlock new cards across multiple runs, providing a means of progression across multiple runs of the game.

Deck Building in the game will take a unique approach to the mechanic. Each card you get will not only have consequences on your deck, but also on the dungeon you're exploring, as the cards in your deck change how the rooms of the dungeon generate. Players will aim to collect cards that not only suit their deck, but have effects on the dungeon that benefit their current circumstances. The game relies on this relationship between building an effective deck and managing the challenges you are going to face as you move forward. A good card may come with a steep cost, one which may prove too difficult to handle if the player hasn't built their deck in a way that equips them to face it.

The game's combat plays similarly to a MOBA game, with the player having several ability slots representing the cards in their hand which they can play to activate the card's ability, and being able to move around to dodge enemy attacks. As an alternative to a mana system, after playing a card, the slot it was in will be locked for a short time based on the played card's cooldown time. Players can also play multiple cards at once, creating synergies that can be significantly stronger than playing cards one at a time.

Combat hinges on the player's ability to react quickly, both to the cards in their hand to attack effectively and the enemies they are fighting in order to not die. The player will not have time to read cards while dodging between enemies, so cards must be simple enough to understand with a single use and have an easily distinguishable icon that communicates what it will do at a quick glance. **Needs Discussion** In order to circumvent the need for precise aiming, offensive abilities will automatically hit a targeted enemy if they are within range (similarly to lock-on mechanics in Zelda or Dark Souls). This lowers the need for precision and allows the player to focus on their hand and dodging. 

Being the most engaging aspect of the game, combat is flashy, action-packed, and somewhat complex, rewarding players for experimenting and learning the underlying mechanics of the game in the same way that the deck building does, pushing the player to keep playing.

Exploration, like combat, is affected by the cards in the player's deck. The player will have to build their deck not only to be powerful in combat, but also in a way that keeps the difficulty of the dungeon manageable. As each room's contents are generated when the player enters, the cards they choose have an immediate impact on the challenges they'll be facing.

## Game Loops

Room Clearing Game Loop
Explore Rooms -> Fight Enemies -> Get Rewards -> Repeat

Single Run Game Loop
Clear Rooms until the player reaches the floor boss -> Fight Floor Boss -> Get Rewards/Edit Deck -> Go to Next Floor -> Repeat until final floor is cleared

Outer Loop
Complete runs -> Unlock new cards/abilities -> Get stronger -> Repeat

(Will need to format this better later)

## Gameplay Elements

### The Player Character

The player character has a health bar, a set hand size (which determines how many ability slots they have in combat), and several modifiers that adjust various stats (how long cooldowns are, speed, amount of damage taken when hit, amount of damage dealt by attacks, etc.). These can be upgraded during runs using sideboard cards, which are discussed below.

### The Deck

The player builds a deck throughout each playthrough. They begin with a "starter deck" which has a number of basic cards that give basic definitions for the dungeon and give them a fair foundation to build off of as they gain new cards throughout the run. 

### The Sideboard

The player also has a sideboard which contains cards that have permanent effects. Sideboard cards are given to the player as rare rewards independently from regular cards and do not effect the dungeon in any way. These function similarly to Relics in Slay the Spire. Unlike the player's deck, the sideboard has a maximum capacity, but this can be upgraded as a part of the meta-progression system.

### Exploring the Dungeon

The dungeon consists of several (probably three or four) floors, each with its own boss, several special rooms (i.e., treasure rooms, shops, etc.), and a procedurally-generated maze of rooms connecting them together (think Binding of Isaac). Each normal room generates upon entry, with things like the hazards within them and the number/types of enemies within them being determined based on the cards in the player's deck. 

Upon clearing a room, the player will be rewarded with gold and potentially a selection of cards they may choose one card from to add to their deck. At the end of each floor, the player will fight its boss, gain a sideboard card and a rare card for their deck, and then have an opportunity to adjust the cards in their deck, removing cards in exchange for gold and reverting their effects on the dungeon.

### Gaining Cards

Whenever the player gains a new card, they will be able to choose from a selection of three cards (potentially more or less based on the effects of their cards) to add to their deck. Each card will list what it does as well as a vague description of the effect taking it will have on the dungeon that will give the player some idea of what will happen as a result of them taking the card (i.e., "Skeletons appear in the dungeon", "The dungeon grows larger", "Treasure appears in the dungeon depths", etc.; basically, enough to get an idea of what it does but not enough to know precisely what it does without prior knowledge). Those dungeon effects will remain in play until the card is removed from the player's deck.

### Bosses

Each floor's boss is determined when the floor is generated and is shown to the player when they enter each floor. A floor's boss should help guide the player's approach to building their deck throughout the floor, but can be faced with any deck to varying degrees of success, preventing the player from having to build their deck specifically to face the floor boss. As players become more familiar with the game, they will learn how to best approach each boss.

## Card Properties

*Main Article: [Cards](https://github.com/Orhu/Summer2023Project/wiki/Cards)*

*Note: Eventually, this section will become a breakdown of all the different types of cards in the game. For the time being though, we will just list out some general ideas for card types.*

Each card has a name, a description, an easily identifiable icon, and an ability attached to it. Abilities can be things like "shoot a fireball projectile at an enemy", "dash forwards", or "heal 5 HP", but could also be negative effects like "lose 1 HP", or "slow yourself for 3 seconds". 

Cards also come in several different colors (currently 4): Gray, Red, Blue, Green. With the exception of Gray cards, cards may only be chorded with cards of the same color. Green cards cannot be chorded at all.

Gray cards (colorless cards) provide general effects that are generally unhelpful on their own and lend themselves more towards being chorded into other cards. Red cards are offensive and are used to damage enemies or apply status effects, or generally to interact with enemies or obstacles in some way (attacks, status inflicting abilities, etc.). Blue cards are defensive or skill cards and do not directly deal damage, typically interacting with the player in some way (blocking, movement abilities, etc.). Green cards are support cards and buffs/debuffs (stat boosts, buff effects, healing, card draw, etc.).

Some cards may incorporate aspects characteristic of cards of other colors, like an attack that also heals or a block that also deals damage. The importance of color is primarily to restrict what kinds of cards can be chorded together, since the behaviors of some cards may be difficult to translate universally to all other cards (i.e., a card that boosts damage would not be particularly useful on a dodging ability).

There are also dungeon cards, which are all tied to cards in the player's deck, that alter the dungeon. These cards are used to determine what enemies can be spawned, what kinds of obstacles can appear in rooms, and various other aspects of the dungeon's generation (number of treasure rooms per floor, for example).

Cards with offensive abilities (i.e., attacks) are typically tied dungeon effects like new enemy types appearing. Cards with defensive abilities (i.e., dodging) are typically tied to dungeon effects like new hazards appearing, but also can change things like the types of rooms that appear. Cards with support abilities (i.e. buffs or healing) are typically tied to dungeon effects that augment generation variables (like size of floors or number of enemies per room). Cards with negative effects generally have effects on the dungeon that benefit the player, while cards with positive or neutral effects generally raise the difficulty of the dungeon or add more variety to it.

## Enemy AI

[TO DO]

## Controls

[TO DO]

***

# Interface

## HUD

***

# Visuals

## Overall Goals

## Art Assets

***

# Audio

## Overall Goals

## Audio Assets

***

# Story

***

# Level Design

