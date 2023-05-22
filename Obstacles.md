# Mechanics

## General

Obstacles are features placed into rooms, each of which has its own unique behaviors. Hazards, a subclass of obstacles, are features which damage or impede the player in some way. Props, another subclass of obstacles, are features that can be destroyed and may produce items, gold, or other pickups as a result.

# Obstacle List

In the below list, the basic behaviors of each obstacle are outlined.

### Basic Obstacles

* **Pits**: Pits are impassible obstacles that can only be crossed by flying entities and projectiles. They do not count as targets when hit and will never be involved in collisions with projectiles.
* **Rocks**: Rocks are basic obstacles that cannot be moved through, but can be destroyed by anything explosive.

### Hazards

* **Dart Trap**: Dart Traps are a turret variant variants of turrets that fire poison blade attacks whenever an entity walks in front of them. 
* **Magic Turrets**: Magic Turrets are a turret variant that fire Mana Bullet projectiles forward in whatever direction they are facing. 
* **Spikes**: Spikes are hazards that damage the player when they walk into them. They cannot be destroyed. They also come in a few variants, such as spikes that can retract and activate on a time interval, or when walked over.

**Note** Turrets: Turrets are a class of hazard that fire projectiles either on an interval or based on a trigger. The projectile the turret fires, the time between projectiles, the way the turret triggers, etc. are all values that can be adjusted, and so turrets come in many variants.

### Props

[None yet]