# Overview
The procedural generation will use a flavor of **wavefunction collapse** that takes in room templates and uses them to determine the rules of the generation. This will also have a list of generatable tiles (this includes enemies) where each element has: the maximum number of times it can spawn in a room, and the times it is guaranteed to generate on a floor. Each tile will also have the following properties determined by the rule inferences made via the templates: the layer it spawns in (ex., floor vs foreground), what other tiles can appear in the same room as it, what tiles can spawn in each of the 4 (may be increased to add diagonals and blocks further away too) direction from it on each layer. The dungeon's overall size will be determined by when it can no longer spawn any rooms due to all of the tiles having spawned their guaranteed number of times, at which point the boss room will spawn.

## Tile Data:
* Max Per Room (sum of card effects)
* Number Per Floor (sum of card effects)
* Layer (rule inferences)
* Room Compatible Tiles (rule inferences)
* Relative Locations To Compatible Tiles (rule inferences)