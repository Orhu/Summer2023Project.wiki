This page houses general information on cards, including a working list of cards that have been designed, a breakdown of card rules, and a list of card keywords.

[Card Numbers Spreadsheet](https://docs.google.com/spreadsheets/d/1LdfFcHdX4XwGDJ0AVbi1oo7ZTBRwZySdYZ8WrfxC_w0/edit?usp=sharing): Please do not edit this spreadsheet without checking first.

# Card Types

Each card type is represented by a different color. With the exception of gray cards, cards may only be chorded with other cards of their type.

Gray: General cards that do not have a specified type. (Basic)
Red: Cards that deal damage to enemies. (Offense)
Blue: Cards that help the player avoid taking damage. (Defense)
Green: Cards that apply buffs/debuffs. (Support)

# Card Keywords 

Augment n [card type]: Applies the listed effect to the next n cards played if they are of the given type.
[multiplier]x damage: Deals damage equal to the multiplier times the player's attack stat.
Focus: Playing a card while this one is active will interrupt it.
Singleton n: Playing this card locks all card slots for n seconds.
Stuns: Applies the stunned status effect on target\*.

\* Target meaning anything that is affected by this card.

# Player Card List

This list is organized by card color (see [Card Types](https://github.com/Orhu/Summer2023Project/wiki/Cards#card-types) for more info).

## Gray

[No cards yet]

## Red

* Slash — Basic melee attack, deals 1x damage.
  * Detailed Description: Attacks in a 120 degree arc in front of the player (the player automatically faces towards targeted enemies). 2s Cooldown.
* Shield Bash — Basic melee attack, deals 0.5x damage, stuns.
  * Detailed Description: Attacks in a 90 degree arc in front of the player stunning any enemies hit by the attack, 4s cooldown.

## Blue

* Shield — Focus. Prevent all incoming damage while the button is held down (up to 3 seconds).
  * Detailed Description: Blocks all incoming attacks so long as the player holds down the button, up to 3 seconds. Nullifies all damage from all attacks (no matter how many connect during the duration of the ability), but also slows player movement to 25% of normal. Cooldown is 1.5 times the amount of time the button is held for, rounded up to the second.
* Parry — Focus. Prevent damage from an incoming attack and deal 1.5x damage to the attacker in response.
  * Detailed Description: Blocks damage from the next incoming attack that lands within 2 seconds and immediately damages whatever enemy attacked for 1.5x damage. The player cannot move while using this ability. 4s cooldown.

## Green

* Strengthen Blow — Singleton 1. Augment 1, Red. Your next attack deals double damage.
  * Detailed Description: Double the damage of the next red card played. Playing this card locks all card slots for 1 second. 3s cooldown.
* Fortify — Gain +1 defense until the end of the encounter.
  * Detailed Description: Player gets +1 to their defense stat until the end of the encounter. Can be used several times in a single encounter. 2s cooldown.

# Dungeon Card List

## Enemies

* Skeleton — An enemy appears in the dungeon.
  * Detailed Description: Adds one ticket for a basic skeleton enemy (basic melee attacks only) into the enemy selection list.
* Slime — An enemy appears in the dungeon.
  * Detailed Description: Adds one ticket for a medium slime enemy. Slimes divide when defeated into two slimes of the next lowest size and only die when they are the smallest size. (large -> medium -> small)

## Obstacles

* Rocks — New obstacles appear in the dungeon.
  * Detailed Description: An obstacle that cannot be moved through. Can be destroyed by anything explosive.
* Spikes — New obstacles appear in the dungeon.
  * Detailed Description: An obstacle that damages the player when stepped on. Deals half a heart of damage.

## Dungeon Augments

* Combat Training — The monsters grow stronger.
  * Detailed Description: Basic enemies have a +15% chance of spawning with the "Trained" status effect, doubling all their damage.
* Monster Armor — The monsters grow stronger.
  * Detailed Description: Basic enemies have a +15% chance of spawning with the "Armored" status effect, halving all damage dealt to them.