# Mechanics

## General

Obstacles are features placed into rooms, each of which has its own unique behaviors. Hazards, a subclass of obstacles, are features which damage or impede the player in some way. Props, another subclass of obstacles, are features that can be destroyed and may produce items, gold, or other pickups as a result.

## Generation

Obstacles are generated manually, having been placed into room templates by hand. Each room template also tracks a list of the obstacles that appear in them and will only be selected if the dungeon deck has all the requisite obstacle cards in it. Additionally, general obstacles may be present in a template which can be filled by any obstacle of a certain class (basic, hazard, prop) in the same method used to select enemies for a room. More information can be found in the [Rooms](https://github.com/Orhu/Summer2023Project/wiki/Rooms) article.

# Obstacle List

In the below list, the basic behaviors of each obstacle are outlined.

### Basic Obstacles

* **Rocks**: Rocks are basic obstacles that cannot be moved through, but can be destroyed by anything explosive.

### Hazards

* **Spikes**: Spikes are hazards that damage the player when they walk into them. They cannot be destroyed. They also come in a few variants, such as spikes that can retract and activate on a time interval, or when walked over.

### Props

[None yet]