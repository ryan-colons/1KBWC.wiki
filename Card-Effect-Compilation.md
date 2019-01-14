# Card Effect Compilation

How to turn a played card into an ordered series of executable commands. This needs to remember to respect control blocks, external modifiers, other effects that could be triggered along the way (maybe more of an execution problem than compilation), and various other issues.

> "Compilation" needs to happen as cards are played (not as they are created), because effects may need to read the current board state to work properly (and then those differences can cascade down to affect other effects).

This informs data structures for card effects and the shape of effect handling code.

## What does an effect look like?
Each card has an ordered list of effects. Effects are objects with fields for specifying how they should be compiled and executed. There are two basic types:

### Control
* Control effects are classes with an abstract method implementation _Compile()_, and a list of effects. The _Compile()_ method returns a new list of effects, having been "controlled" in some way.
* Loops: how to determine how many times the effects are run.
  * specify a collection of game items to iterate over (e.g. for each player, for all red cards). For each element in the collection, _Compile()_ duplicates the entire list of effects with that element passed in as [input](#input).
  * specify a number of times to run all the effects in the list. For example, if there are 2 effects and you ask _Compile()_ to do 3 loops, you end up with 6 effects (the 2 effects in order, repeated 3 times).
* Conditions: how to determine whether the effects are run
  * e.g. specify part of the game state to read and compare against a value (or another part of game state to read)
  * use Condition and RunTimeValue classes for this
* Choose X Effects
  * e.g. specify a collection of effects, the number, and the player. That player chooses that number of effects from the collection. Only those effects are returned.
* Choose X Items as Input
  * e.g. specify a collection of game items, the number, and the player. That player chooses that number of items from the collection. Add those items as parameters to each effect in the effects list.
  * instead of game items (like cards or players), it could be a set/range of values (e.g. choose a number 1-10).

### Effect
* "Regular Effects" are classes with an abstract method implementation _Run()_, which runs code corresponding with the desired [effects](https://github.com/rycoll/1KBWC/wiki/Card-Effect-Verbs).
* Each effect class can have its own constructor, fields and helper methods, depending on what it needs to _Run()_.
  * For example, the effect SET_PLAYER_POINTS has fields for the player to effect and the number of points. These need to be set before _Run()_ can be called.
* For now, all cards are discarded after being played. This will need to change later.
  * Cards will need some sort of field or method implementation for determining what happens to them after play (e.g. discard vs table vs face-down table vs destroy vs back to hand...)
  * There will need to be code for dealing with persistent effects, modifiers, and triggered effects.

> **NOTE:** Basically all fields need to be able to read the current game state, as an alternative to simply having a set number. For this reason, the RunTimeValue class is used for every field in an effect class. At the moment, this necessitates a lot of casting and (therefore) error checking, which will need to be streamlined somehow. RunTimeValues also help with serializing cards, as it prevents recursion when the data structure is saved.

| Effect Name        | Description                        | Required fields              |
|--------------------|------------------------------------|------------------------------|
|Add to Hand         | Adds a card to a player's hand     | Player, Card                 |
|Set Points          | Set a player's score               | Player, Int                  |
|Set Max Hand Size   | Set a player's max hand size       | Player, Int                  |
|Set Draw Size       | Set a player's draw per turn       | Player, Int                  |
|Set Win Condition   | Set a player's win condition       | Player, Condition            |
|Send To Hand        | Put a card in a player's hand      | Card or PlayedCard, Player   |
|Discard             | Put card in discard                | Card or PlayedCard           |
|Destroy             | Destroy a card                     | Card or PlayedCard           |
|Change Owner        | Give a played card to a player     | PlayedCard, Player           |
|Duplicate           | Duplicate a card                   | PlayedCard or Card (implementation varies, may need to be split among more effects) |
|Deck                | Put a card in deck                 | Card or PlayedCard, TOP/BOTTOM/RAND enum for deck location |
|Add Tag             | Add tag to a card                  | String, card                 |
|Set Flag            | Set global flag                    | String                       |
|Set Counter         | Set global counter                 | String, Int                  |
|Set Var             | Set global variable                | String, String               |
|Toggle Turn Order   | Reverse turn order                 |                              |
|Set Player Turn     | Make it a player's turn            | Player                       |
|Add Listener        | Add a global listener              | Listener                     |
|Roll Dice           | Roll a XdY and return result       | Int, Int                     |
|Shuffle Deck        | Shuffle deck                       |                              |
|OOE                 | Out of engine                      | String (message), Type (return type) |

## Input

CardEffects can override a virtual method _HandleInput()_. This takes in a single object. The method should try, on a case-by-case basis, to use the object to overwrite one of the fields it uses to _Run()_. This involves a lot of casting and type checking. Every CardEffect can set an _IgnoreInput_ flag, which causes HandleInput() to do nothing (although this check must be implemented in _HandleInput()_ everytime).

There are probably some improvements that could be made here. There may be edge cases that this fails to provide for, but none have been recognised yet.