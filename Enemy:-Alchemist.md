# Alchemist (Enemy)
## Overview
Belongs to the [Goblins](https://github.com/Orhu/Summer2023Project/wiki/Enemy-Family:Goblins) family.

The alchemist walks to the player until it gets line of sight, at which point it throws a randomly selected potion at the player. If the potion connects directly, it deals damage. If the potion misses, it still explodes on the ground where it was originally aimed. No matter how the potion is destroyed, it leaves a lingering effect in a small AoE due to the potion fumes.

Potion options:
* Just Water: Linger applies Soaked.
* Ghost Pepper Potion: Linger applies Burning.
* Cobwebs in a Bottle: Linger applies Freezing.
* Hush Potion: Linger applies Silenced.

## Finite State Machine
Coming soon