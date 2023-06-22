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

Cardificer is a 3rd person, top-down dungeon crawler/deck-builder game. The player plays as the Joker, a mysterious spellcaster who has been trapped within a cardboard dungeon by the Cardificer, an evil wizard with the power to turn anything into cards. The Joker aims to defeat the Cardificer who lurks deep within the dungeon, hoping to earn their freedom. As they explore the dungeon, the player will collect magic spell cards and use them to construct unique magic runes that augment the basic spells on the cards, building a wide range unique attacks.

## Design Pillars

The Pillars of the games design are:

### Strategy

Players must strategically choose which cards to add to their deck, considering simultaneously the consequences taking it will have on their deck and how it will synergize with the cards already within their deck.

### Learning through Experience

Players will become more familiar with the game's mechanics, it's cards, and the behavior of enemies as they play. By learning across several runs, players will get better at the game.

### Replayability

In each run, the player will unlock new cards, new dungeon modifiers, and other ways to interact with the game. These unlockables create new ways to interact with the game and open up new strategies for players to experiment with, giving incentive to play the game over and over rather than just trying to make it through once. Additionally, the dungeon's rooms and the cards you obtain are decided randomly, meaning no two runs of the game will be the same, providing even more incentive to play the game over and over.

## Key Features

### Cards

In each run, the player will build a deck composed of cards they gather from booster packs found throughout the dungeon. These cards each have a unique "base spell", an attack that defines all combos (called "chords") built using it as the base (or "root"). There are a huge range of spells in the game, ranging from a basic slashing attack to a fireball that burns anything it touches to summoning giant asteroids down from the sky. Within this system, there are over 13 million different possible combinations of cards that can be created, many of which will dramatically change the base spell.

All cards have a cooldown, a base spell, and a chord effect. The cooldown determines the amount of time the player must wait after casting a card to play another card in the same hand slot (see Combat section below). The base spell is the action that is played when the card is used as the root of a chord (or when played by itself). The chord effect is the effect that is applied onto the root card of a chord the card is used in.

Cards are gained through a draft format. Whenever the player opens a standard booster pack, they must select one of three random cards to add to their deck. Providing the player with several options gives them much more control over the kind of deck they build, but also creates situations where the player must take a card they are not familiar with, encouraging experimentation, or a card that doesn't work well with their deck, creating some risk  when opening packs, especially later on in a run.

The player begins the game with a deck of 7 cards selected via a short draft sequence where the player opens 8 booster packs. Throughout a normal run, the player will encounter, on average, 24 booster packs distributed throughout treasure rooms and boss rooms (with 2 appearing after each floor's boss is defeated and approximately 18 appearing in treasure rooms spread across all 4 floors of the dungeon). The player will also be able to gain cards from defeating minibosses, which grant rare cards, and in shops found on each floor, where the player can exchange gold gathered throughout the game for single cards and booster packs.

There are a total of 60 cards in the game, 12 of which are rare.

### Combat

The player will fight against enemies throughout the dungeon, using a MOBA-esque ability system that maps each card in the player's hand to a key on the keyboard. Combat is fast-paced, so cards are represented by unique icons called "runes" that allow the player to easily identify what cards are in their hand without needing to read the cards' text. Players will also be moving around and dodging enemy attacks as they fight. This makes it extremely important for cards to be easily identifiable so that the player can split their attention easily between selecting cards and dodging attacks.

Each card in the player's deck has a "Chord Effect", an effect that can be added onto other cards when two or more are played together. This system, called Chording, allows the player to play combos, using multiple cards at the same time to enhance the power of a "root" card. Chorded cards inherit the behavior of the "root card", the first card played in the chord, and additional cards in a chord will each apply their chord effect onto the root card. For example, a chord with a slash attack as its root and a fireball as an additional card will act as a slash attack normally would, but it will now inflict the burning status effect on any enemies it hits thanks to the fireball card. There are different behaviors that occur when a card is chorded with a duplicate of itself, essentially "leveling up" the spell and making it dramatically stronger, much more than chording it with another card would.

### The Dungeon

The dungeon is a multi-floor labyrinth of rooms full of cards, enemies, hazards, and bosses. The dungeons generation is done procedurally, but can be influenced by Dungeon Effects (or Dungeon Modifiers) selected by the player before they proceed to the next floor after they defeat a boss. These cards may change the kinds of enemies that spawn on the next floor, augment enemy stats (i.e., causing more enemies to spawn, but reducing their overall health and damage), or alter the generation of the dungeon's layout (i.e., causing more treasure rooms to spawn on the floor).

### Metaprogression

Each time the player finishes a run, if certain milestones were reached, the player is able to open a booster pack containing three cards the player has 
not yet unlocked. These cards are then permanently added to the pool of cards available in booster packs. These unlockable cards have more complex behavior than cards the player initially has available to them, offering a natural progression of complexity to the overall game as players continue playing.

***

# Game Mechanics

## Core Gameplay

The core gameplay of this game will involve players exploring a procedurally generated dungeon, fighting enemies, and gathering cards to build a deck and augment the dungeon in ways that benefit them strategically. Additionally, players will be able to unlock new cards across multiple runs, providing a means of progression across multiple runs of the game.

Deck Building in the game will take a unique approach to the mechanic. Cards are gained via a draft system in which the player and Dungeon Master take turns picking a card from every booster pack the player opens. Each time the player takes a card, they are changing the way their deck plays and removing ways the dungeon could generate that could make it more difficult for them to win later on. Players will aim to collect cards that not only suit their deck, but also force the Dungeon Master to select cards that benefit them and make the dungeon easier. The game relies on this relationship between building an effective deck and managing the challenges you are going to face as you move forward. Taking a good card may come at a steep cost, one which may prove too difficult to handle if the player hasn't built their deck in a way that equips them to face it.

The game's combat plays similarly to a MOBA game, with the player having several ability slots representing the cards in their hand which they can play to activate the card's ability, and being able to move around to dodge enemy attacks. As an alternative to a mana system, after playing a card, the slot it was in will be locked for a short time based on the played card's cooldown time. Players can also play multiple cards at once, creating synergies that can be significantly stronger than playing cards one at a time.

Combat hinges on the player's ability to react quickly, both to the cards in their hand to attack effectively and the enemies they are fighting in order to not die. The player will not have time to read cards while dodging between enemies, so cards must be simple enough to understand with a single use and have an easily distinguishable icon that communicates what it will do at a quick glance.

Being the most engaging aspect of the game, combat is flashy, action-packed, and somewhat complex thanks to the chording system described above, rewarding players for experimenting and learning the underlying mechanics of the game in the same way that the deck building does, pushing the player to keep playing. 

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

[Post Prototype] The player builds a starter deck by drafting a series of several booster packs at the start of a run. This gives the player some control over their starting deck and the dungeon right off the bat. They gain more cards throughout their run as they open booster packs during exploration.

### The Sideboard

The player also has a sideboard which contains items that have permanent effects that dramatically alter the player's abilities. Sideboard cards are given to the player as rare rewards independently from regular cards and do not effect the dungeon in any way. These function similarly to Relics in Slay the Spire. Unlike the player's deck, the sideboard has a maximum capacity.

### Exploring the Dungeon

The dungeon consists of several (probably three or four) floors, each with its own boss, several special rooms (i.e., treasure rooms, shops, etc.), and a procedurally-generated maze of rooms connecting them together (think Binding of Isaac). Each normal room generates upon entry, with things like the hazards within them and the number/types of enemies within them being determined based on the cards in the player's deck. 

Upon clearing a room, the player will be rewarded with gold and potentially a selection of cards they may choose one card from to add to their deck. At the end of each floor, the player will fight its boss, gain a sideboard card and a rare card for their deck, and then have an opportunity to adjust the cards in their deck, removing cards in exchange for gold and reverting their effects on the dungeon.

### Gaining Cards

[Post-Prototype] Whenever the player opens a booster pack, they will be able to choose from a selection of three cards (potentially more or less based on the effects of their cards) to add to their deck. Each card will list what it does as well as a description of its Dungeon Effect (i.e., "Skeletons appear in the dungeon", "The dungeon grows larger", "Treasure appears in the dungeon depths", etc.; basically, enough to get an idea of what it does but not enough to know precisely what it does without prior knowledge). Once the player selects a card, the Dungeon Master (a computer-controlled AI) will select one of the remaining two cards to add to the Dungeon Deck. The last card is then discarded. Some sideboard items may alter the sequence in which drafting cards takes place.

The player can also gain cards from shops, where they can buy cards in exchange for gold collected throughout the dungeon, and from Card Printers found after boss rooms, which allow the player to remove cards from their deck or print duplicates of cards in their deck in exchange for gold.

### Bosses

Each floor's boss is determined when the floor is generated and is shown to the player when they enter each floor. A floor's boss should help guide the player's approach to building their deck throughout the floor, but can be faced with any deck to varying degrees of success, preventing the player from having to build their deck specifically to face the floor boss. As players become more familiar with the game, they will learn how to best approach each boss.

## Card Properties

*Main Article: [Cards](https://github.com/Orhu/Summer2023Project/wiki/Cards)*

*Note: Eventually, this section will become a breakdown of all the different types of cards in the game. For the time being though, we will just list out some general ideas for card types.*

Each card has a name, a description, an easily identifiable icon, and an ability attached to it. Abilities can be things like "shoot a fireball projectile at an enemy", "dash forwards", or "heal 5 HP", but could also be negative effects like "lose 1 HP", or "slow yourself for 3 seconds". 

Cards also come in several different colors (currently 3): Red, Blue, Green. Chording mechanics are only applicable to red cards, as blue cards are casted automatically upon being selected and green cards do not enter the player's hand.

Red cards are offensive and are used to damage enemies or apply status effects, or generally to interact with enemies or obstacles in some way (attacks, status inflicting abilities, etc.). Blue cards are buff/debuffs or support abilities that help the player in some way without directly creating an attack. Green cards are permanent upgrades that are added to the player's sideboard and have passive effects tied to them that aid the player (stat boosts, permanent buff effects, improving card draw, etc.).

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

