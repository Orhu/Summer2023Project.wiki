# Mechanics

## General

Obstacles are features placed into rooms, each of which has its own unique behaviors. Broadly, there are 5 categories of obstacles: chests, blockers, turrets, floor traps, and pits. Each obstacle category has a generic form that spawns when there are no cards that give guidance to the type of obstacle to spawn.

Obstacles are placed into templates by category (i.e. blockers are placed in as blockers rather than specific obstacles) as "generic obstacles". They may have preferred forms, basically a specific obstacle of the category that the template wants to make the generic obstacle into. If that preferred form is not accounted for in the dungeon deck (the dungeon cards associated with the cards in the player's deck), then the obstacle will be set as the generic obstacle of it's category. If there is no preferred form for an obstacle, its form will be selected at random from the pool of cards created by all cards in the dungeon deck for obstacles of the generic obstacle's category.

(OPTION: We may choose to randomly assign the obstacles with preferred forms based on a random selection like with obstacles without preferred forms. This may be a time consuming to have play out during room generation, though, so just setting each obstacle to a generic form is probably preferable.)

~~Hazards, a subclass of obstacles, are features which damage or impede the player in some way. Props, another subclass of obstacles, are features that can be destroyed and may produce items, gold, or other pickups as a result.~~ [DEPRECATED]

## Obstacle Categories

### Chests

Chest obstacles are obstacles that can be easily destroyed by the player with attacks and often drop pickups like hearts and gold. The generic chest obstacle is a pot [something card themed].

### Blockers

Blockers are obstacles that are either difficult or impossible to destroy. Typically, if a blocker can be destroyed at all, it would only be able to be destroyed by explosive damage (i.e. bombs). The generic blocker is a rock.

### Turrets

Turrets are obstacles that fire projectiles. They are impossible to destroy. The manner in which the turret fires projectiles (i.e. on a trigger or automatically), the projectiles they fire, and their fire rate can be adjusted. The generic turret is the Magic Turret.

### Floor Traps

Floor traps are floor-based obstacles that the player and enemies can move over. They cannot be destroyed. These traps may deal damage, apply status effects, or have other effects that trigger when the player walks over them. The generic floor trap is no floor trap (they will not spawn if there are no floor traps of the corresponding type in the deck).

### Pits

Pits are floor-based obstacles that are impassible by the player. They cannot be destroyed but can be crossed over by flying entities and projectiles. The type of pit that spawns will be the same as all connected pits (i.e., if a pool of water is the type of pit, all connected pit obstacles are pools of water). The generic pit is a pit.

# Obstacle List

In the below list, the basic behaviors of each obstacle are outlined.

### Chests

* **Pot**: Pots are the generic chest obstacle. They cannot be moved through, but can be destroyed by attacks. They have a random chance of dropping items from their loot table when broken (will be added later).

### Blockers

* **Rocks**: Rocks are the generic blocker obstacle. They cannot be moved through, but can be destroyed by anything explosive.

### Turrets

* **Dart Trap**: Dart Traps are a turret variant variants of turrets that fire poison blade attacks whenever an entity walks in front of them. 

* **Magic Turrets**: Magic Turrets are the generic turret obstacle. They a turret variant that fire Mana Bullet projectiles forward in whatever direction they are facing. 

***Note** — Turrets fire projectiles either on an interval or based on a trigger. The projectile the turret fires, the time between projectiles, the way the turret triggers, etc. are all values that can be adjusted, and so turrets come in many variants.*

### Floor Traps

* **Spikes**: Spikes are hazards that damage the player when they walk into them. They cannot be destroyed. They also come in a few variants, such as spikes that can retract and activate on a time interval, or when walked over.

### Pits

* **Pits**: Pits are the generic pit obstacle. They are impassible obstacles that can only be crossed by flying entities and projectiles. They do not count as targets when hit and will never be involved in collisions with projectiles.
