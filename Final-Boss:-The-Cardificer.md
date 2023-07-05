# The Cardificer, Final Boss

- The Cardificer is a vastly different boss fight from the other fights in the game. The boss maintains a deck, with his own hand of cards that functions similarly to the player's. He has 4 card slots, which are shown by runes displayed in an arc over his head (kind of like the health bars were). These cards are notably not player cards, but cards unique to the Cardificer's deck. He is unable to chord cards like the player is.
- Additionally, there is a bit of a process leading up to this fight that helps make it more dramatic.


## The Opening
- The Cardificer begins each fight by making the player select a [Fight Card] that will determine the way the fight will go. There are 5 [Fight Cards] to choose from, each of which makes the fight go slightly differently.


## Fight Cards
- Master of Minions: The Cardificer shall summon basic enemies throughout the fight.
- Master of Spells: The Cardificer shall gain add three additional spell cards to his deck.
- Master of Legends: The Cardificer shall summon a legendary enemy to aid him.
- Master of Champions: The Cardificer shall gain the powers of his champions.
- Master of the Game: ??? (Not shown: The Cardificer grows significantly more powerful and gains a bunch of very meta cards that affect the game directly. This is the ultimate version of the fight.*)


## General
- In general, the Cardificer's deck has 21 cards, consisting of 2 copies of 10 different cards, plus 1 copy of an eleventh card. The cards are as follows:
	- Stardust — Summons a bunch of projectiles that hang in place around the room for a while until they decay (~10s). (CD = 15s)
	- Planar Walk — Summons lines of projectiles that are fired at trajectories that create a small safe spot in the room that rotates around the outside wall. (remove from deck when [Master of Dungeons] is selected) (CD = 30s (attack lasts ~15-20s)
	- Cosmic Lance — Throws a long projectile down the center of the room that spawns smaller, circular projectiles along either side. (CD = 10s)
	- Cursed Sword — Creates a sword that hangs above the player's head for 5 seconds before stabbing downwards (the player must be moving straight in any direction to dodge this). If they are hit by the sword, they suffer 1 stack of curse. (CD = 10s)
	- Verdict — Summons a swarm of slow-moving projectiles that home to the player (similar to judgement, but slower and with weaker homing. (CD = 12s)
	- Demolish — Fires several projectiles in all directions that explode on impact. These projectiles can damage the Cardificer and are not phantasmal. (CD = 15s)
	- Darkness — The boss room is darkened for 15s. (CD = 6s)
	- Channel — After 5 seconds, all card slots are immediately reopened. (CD = 5s)
	- Counterspell — If present in the Cardificer's hand, this card is not played. Instead it is saved until the player casts a Rare spell, or the 10th spell they cast after this card enters the Cardificer's hand, and played in response, causing the spell to fizzle. (CD = 8s)
        - Board Wipe — All active projectiles and effects on all entities are instantly destroyed/removed. (CD = 15s) (done via cleansing all entities in the room and destroying all active projectiles)

- The Cardificer does not move, but remains stationary in the center of the room for the duration of the fight.

Each [Fight Card] adds various cards to this deck:

## Master of Minions
- Adds several cards that can summon enemies to preset positions in the room)
	- Sound the Horns — Spawns 2 random basic enemies from the goblin family. (CD = 15s)
	- Raise Dead — Spawns 2 random basic enemies from the skeleton family (not the soul mechanic ones). (CD = 15s)
	- Summon Vermin — Spawns 2 random basic enemies from the sewer dweller family. (CD = 15s)
	- Search the Cosmos — Spawns 2 random basic enemies from the cosmic cultist family. (CD = 15s)
	- Forge Pact — Spawns 2 random basic enemies from the devil family. (CD = 15s)

## Master of Spells
- Add any 3 of the following spells to the deck
	- Fireball
	- Icicle Spray
	- Lightning
	- Bubble
	- Orbiter Shield
	- Thorn Swarm
	- Poison Blade
	- Mana Bullet
	- Plague Cloud
	- Rewind Orb
	- Fire Breath
	- Burning Air
	- Spectral Arrow
	- Echoing Shout
	- Wildfire
	- Boulder Lob
	- Acid Spit
	- Shatterbone
	- Icy Blast
	- Tracing Shot
	- Haze
	- Cursed Skull
	- Escape Velocity
	- Freezing Wind
	- Bolt of Light
	- Glacier
	- Shockwave
	- Plasma
	- Waterspout
	- Seedlings
	- Sludgeball
	- Sticky Bomb
	- Bolt of Night
	- Gamma Burst
	- Leeching Touch
	- Clusterbombs
- Note that these don't get chorded and several may need slight tweaks to scale up to the size of the Cardificer, but are otherwise identical to the versions of these cards that the player has.
- Also worth noting that the Cardificer can have cards the player hasn't unlocked, so this is a really cool way to tease locked cards to the player.

## Master of Legends
- This adds no cards, but spawns one legendary enemy in the room along with any enemies directly tied to that legendary enemy's encounter.

## Master of Champions
- This adds the following cards:
	Floor Boss Cards:
	- Cauldron of Desire — Copies the behavior of the Cauldron of Desire's card picking attack, summoning any one of its attacks. The animation for using this card places a (legally distinct version of a) YuGiOh card into the Cardificer's hand. (CD = 20s)
	- The Lost Creature — Copies the behavior of The Lost Creature's [Reflect] attack, fizzling player attacks for a brief period of time and firing them back at the player. The animation for using this card places a (legally distinct version of a) Pokémon TCG card into the Cardificer's hand. (CD = 20s)
	- Black-Petaled Flower — Copies the behavior of the Hero of Black Petals' [Sealing Circle] attack. The animation for using this card places a (legally distinct version of a) Magic: The Gathering card into the Cardificer's hand. (CD = 20s)
	
## Master of the Game
- This version of the boss fight is meant to be extremely difficult. The Cardificer's health is doubled if this card is selected. The boss also uses borderline cheaty cards that are not particularly fair to play against.
	Meta Cards:
	- Golden Shield — Creates a permanent shield around the Cardificer that activates when more than 64 damage (subject to change) is dealt to the Cardificer in the span of 5 seconds. This card is automatically played at the start of the boss fight and is not present in the Cardificer's normal deck.	
	- Time Warp — Causes the game's time scale to move back and forth between 0.5x and 1.5x for about 10 in-engine seconds. (CD = 25s)
	- Wrath — Causes one corner of the room to be hit with what looks like a punching fist that appears from the sky. (CD = 15s)
	- Spell Override — All active projectiles (not bombs) belonging to the player are destroyed and replaced by duplicate copies of said projectiles, now belonging to the Cardificer, aimed in the direction of the player.
 	- Summon Foes — Spawns 8 completely random enemies of any quality and any family into the room (including minibosses). The Cardificer disengages from combat until these enemies are defeated. (CD = N/A). All enemies have double their movement speed and health.
	- Duplicate Card — The Cardificer duplicates the next spell you cast and adds it to his deck. (CD = 10s)
	- Top Deck — The Cardificer draws a card to aid in the current situation of the fight: (CD = 5s)
		- If the Cardificer has less than 5% HP, draw Second Wind (only one time)
		- If the Cardificer currently only has one slot available, draw Channel
		- If the Cardificer currently has more than 4 stacks of status effects across all effects, draw Board Wipe
	- Second Wind — The Cardificer recovers 20% HP (not normally in the deck, spawns in as a result of Top Deck). (CD = 7s)

* Defeating the Cardificer after picking this card will unlock the secret card I have been so secretive about (is substituted in for whatever card pack the player would have unlocked if they were going to).

[\~\~\~] = Attack names, headers, etc.