# Cauldron of Desire (Floor Boss)
## Overview
The Cauldron of Desire is a Floor Boss.

When the player enters the boss room, they see the Cauldron in the center of the room. It looks inanimate until the player approaches it, after which point it spins around to reveal its face and the boss fight begins.

The Cauldron of Desire has a few states:
- Card Picking
- Card Playing
- Moving

The Cauldron of Desire can be positioned in one of 5 spots:
- Middle of the room
- Center of top left quadrant
- Center of top right quadrant
- Center of bottom left quadrant
- Center of bottom right quadrant

## States 
### Card Picking
The Cauldron of Desire draws one card at a time, revealing them to the player as they are drawn. The Cauldron of Desire draws three cards which determine its next attack pattern.

### Card Playing
The Cauldron of Desire has several attacks depending on which cards are drawn. It plays them sequentially, not all at once.
### Moving
The Cauldron of Desire moves to one of its other positions. It must move during this phase (can't select the spot it is on currently). To move, it hops around in a manner reminiscent of the Iron Maiden enemy in Enter the Gungeon.

## Attacks
The Cauldron of Desire's attacks are empowered versions of cards available to the player.

### Spectral Arrow
Launches several small volleys of arrows over time. Each volley turns to the player after a short delay, and fires in that direction.

### Whirlpool
Fires bullets in a whirlpool pattern that expand from the Cauldron's current position.

### Gamma Burst
Creates 4 large large lasers that fill the room in the cardinal directions. Then, starts spinning slowly.

### Plague Cloud
Puffs several slow moving clouds that linger, dealing damage to the player if inside.

### Escape Velocity
Summons an orbiting shield of asteroids that block incoming projectiles. After some delay, launch the remaining orbitals out from the pot's position.

### Echoing Shout
Fires fast-moving projectiles in all directions originating at the Cauldron.

## Finite State Machine
```
Cauldron of Desire Starts in Draw Card State

Draw Cards:
	- On State Enter:
		- Draw X cards (attack sequences) randomly, then display them to the player one at a time.
	- Transitions:
		- Have all cards been drawn?
			- If true, switch to Attack Card state 

Play Cards:
	- On State Enter:
		- Play all drawn cards (X second delay between each attack sequence, Y second delay between each attack)
	- Transitions 
		- Have I played all drawn cards? 
			- If true, switch to Move state 

Move:
	- On State Enter:
		- Pathfinding Target one of the five positions that is not my current position 
		- Request and follow path 
	- Transitions: 
		- Have I reached my destination?
			- If true, switch to Draw Card state
```
