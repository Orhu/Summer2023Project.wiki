## General stuff

The game is a deck builder/dungeon crawler mix, where the cards in your deck influence the generation of the dungeon as well as your abilities.

Dungeons are a series of square rooms connected to one another, and within each room are either enemies to fight or some other special things like a treasure chest with a new card, a shop, etc.

## Cards
[Tentative]

Cards are gained as the player traverses the dungeon, awarded when a player clears a room, opens a chest, or buys a card in a shop, as a few examples. Each card has two sides: One which determines the behavior of the card when the player uses it in combat/an immediate effect on the player; One which affects the dungeon in some way.

## Combat
[Tentative]

Combat works via a MOBA-like ability system where each card in your hand corresponds to a different ability hotkey. Upon activating an ability, the slot the ability was in will be disabled on a cooldown determined by the card played from it. Cards are immediately drawn to fill in empty slots and any card can fill any slot.

Players will have to navigate around enemies in combat similarly to Enter the Gungeon or The Binding of Isaac and will use their cards to attack in real time. Card draw is determined based on cooldowns, however new cards are drawn immediately upon a card being used. If multiple cards are used simultaneously (see [Card Chording](https://github.com/Orhu/Summer2023Project/wiki/Core-Game-Design-Doc#card-chording)), cards are filled from left to right, or in the order the abilities were activated. 

Enemies will have predictable AI, allowing the player to learn how to fight each one as they play.

### Card Chording

Card Chording is a tentative mechanic that lets players synergize card abilities together by playing them at the same time (the term chording comes from music, since notes played at the same time form chords). Depending on how card abilities are implemented, these synergies may be procedural, in that there would be some base attack that is modified by abilities, saving us from having to design specific synergies for every possible combination of cards being activated at the same time, while still letting us do so with certain card combos to create more formal synergies.

Of course, the more cards you commit to a chord, the stronger it can become, but the cost of this is a longer cooldown being applied to all ability slots used in the chord (something we will figure out how/if we should balance/do after a formal prototype is built).

## Dungeon Generation

The dungeon generates in different phases, allowing cards you gain on a floor to immediately influence the way the dungeon generates. The first phase of generation occurs when you enter the floor, where the room-by-room layout of the floor is determined. The second phase of generation occurs when the player enters a room, where all enemies, obstacles, and other effects/hazards are placed into the room. Once a room is generated, it will not change again.

Dungeon generation is determined by the 