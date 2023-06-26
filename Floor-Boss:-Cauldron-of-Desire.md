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

### Moving
The Cauldron of Desire moves to one of its other positions. It must move during this phase (can't select the spot it is on currently). To move, it hops around in a manner reminiscent of the Iron Maiden enemy in Enter the Gungeon.

### Card Playing
The Cauldron of Desire has several attacks depending on which cards are drawn. It plays them sequentially, waiting 10 seconds before playing the next attack.

## Attacks
The Cauldron of Desire's attacks are empowered versions of cards available to the player.

### Spectral Arrow
Launches a small volley of spectral arrows in random directions. After a short delay, the spectral arrows begin homing towards the player until their lifetime ends. 

### Whirlpool
Fires bullets in a whirlpool pattern that expand from its current position.

### Gamma Burst
Creates 4 large large lasers that fill the room in the cardinal directions. Then, starts spinning slowly.
_Simpler Alternative: Fires lasers on cardinal directions, then diagonals._

### Icicle Spray
Creates a moderate range cone of bullets aimed at the player.

### Rewind Orb
Fires several rewind orbs, in random directions.

### Plague Cloud
Pushes out four slow moving clouds of poison gas in the cardinal directions, then four more in the diagonal directions.

### Wildfire (may be too difficult to implement)
Creates prison-bar pattern of projectiles that the player must stand between to dodge the attack. This attack is telegraphed first with phantasmal projectiles that deal no damage. This attack can come from any of the 4 cardinal directions.

### Bubble
Fires several Bubble attacks in random directions that move slowly and bounce around the room.

### Orbiter Shield
Summons an orbiting shield of bullets that block incoming projectiles. After some delay, launch the remaining orbitals out from the pot's position.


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
