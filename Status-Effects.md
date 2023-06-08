# Overview

Status effects are effects that can be applied to entities by attacks and abilities. They last for a set period of time and expire at the end of a set duration. Status effects may also be stackable, increasing its effects in various ways for each stack applied.

For the sake of design, each "element" (a system used for organizing cards of similar nature) has one positive and one negative status effect tied to it (not all elements have both positive and negative status effects tied to them though, and some don't have any status effects tied to them). Additionally, some status effects are used by other elements (i.e., stunned is used by shield bash despite not being an earth card). If a status effect has [???] next to it, that means it's effect has not yet been designed.

The duration limits on different status effects can be negated by various cards, which allow a status effect to be applied some set amount of time, such as until end of encounter (current room is cleared), until another status effect is suffered, etc.. 

[Status Effects Numbers Spreadsheet](https://docs.google.com/spreadsheets/d/1LdfFcHdX4XwGDJ0AVbi1oo7ZTBRwZySdYZ8WrfxC_w0/edit#gid=487708463)

# List of Status Effects

## Normal Status Effects

* Blazing: Anything that comes into contact with a blazing entity suffers one stack of the burned status effect in addition to any on touch damage. Blazing entities do not take damage from on touch sources. (fire+)
* Bleeding: Bleeding enemies suffer ticking damage. Bleeding is automatically removed whenever the player is healed, but cannot be removed by being cleansed. Bleeding can be inflicted on purified entities. (steel-)
* Burning: Burning entities suffer ticking damage. Burn can be put out by being soaked or cleansed. (fire-)
* Charged: Entities that pass within a tile of charged entities take 1 HP of damage every second. With each stack, the range of this area increases by 1 tile and the damage rate is halved (1s -> 0.5s -> 0.25s). (Note: The Thunder Beast spawns with three permanent stacks of this status effect) (electric+)
* Chilling: Chilling entities slow any other entity within 1 tile of them. Each stack of chilling expands this region by 1 tile. (cold+)
* Cursed: Cursed entities take double damage. Each stack of curse extends the duration of the status effect by 1s up to 5s. (dark-)
* Flowing: Flowing entities have +0.5 tiles/s of movement speed. Each stack increases the entity's speed by an additional 0.5 tiles/s (0.5 -> 1 -> 1.5 -> ...) . (water+)
* Fortified: Fortified entities take half damage when hit, rounded down. Attacks that deal 1 HP instead deal 0 HP. Each stack increases the duration of the effect by 2s up to a maximum of 10s. (steel+)
* Invigorated: Cooldown recovery speeds are doubled while invigorated (i.e., every 1 second that passes counts as 2 seconds passing for the cooldown). (magic+)
* Poisoned: Poisoned entities suffer ticking damage that increases for every stack applied. (poison-)
* Purified: Purified entities cannot suffer any status effects. Each stack increases the duration of the effect by 2s up to 10s. (light+)
* Regenerating: Regenerating entities heal 1 HP every 0.5s. Each stack of regenerating increases the amount of HP healed per tick by 1. (nature+)
* Rooted: Rooted entities cannot move. (nature-)
* Shocked: Shocked entities are slowed dramatically until they make contact with another entity, at which point 2 DMG is dealt to both entities. (electric-)
* Silenced: Cannot play cards or attack. (magic-)
* Slowed: Reduces movement speed. (cold-)
* Soaked: Soaked entities automatically receive 2x stacks of a status effect when inflicted. Each stack increases the duration of the effect by 2s up to 10s. (water-)
* Stunned: Stunned entities cannot move and are unable to attack/play cards (rooted and silenced). (earth-)
* Sturdy: Sturdy entities cannot be knocked back by attacks. (earth+)
* Venomous: Venomous entities apply one stack of poison status effect for each stack of venomous on them whenever another entity touches them. If the player becomes venomous, they do not suffer on touch damage while they are venomous. (poison+)


## Special Status Effects

* Exhausted: Exhausted entities take double damage, become rooted and silenced. (only applied to self via actions)
* Intangible: Intangible entities cannot be hit by attacks or damaged. (only applied to self via actions)