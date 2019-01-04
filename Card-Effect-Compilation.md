# Card Effect Compilation

How to turn a played card into an ordered series of executable commands. This needs to remember to respect control blocks, external modifiers, other effects that could be triggered along the way (maybe more of an execution problem than compilation), and various other issues.

> "Compilation" needs to happen as cards are played (not as they are created), because effects may need to read the current board state to work properly (and then those differences can cascade down to affect other effects).

This informs data structures for card effects and the shape of effect handling code.

## What does an effect look like?
Each card has an ordered list of effects. Effects are objects with fields for specifying how they should be compiled and executed. There are two basic types:

### Control
* Control effects are classes with an abstract method implementation _Compile()_, and a list of effects. The _Compile()_ method returns a new list of effects, having been "controlled" in some way.
* Loops: how to determine how many times the effects are run.
  * specify a collection of game items to iterate over (e.g. for each player, for all red cards). For each element in the collection, _Compile()_ duplicates the entire list of effects with that element passed in as input.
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

> **NOTE:** Basically all fields need to be able to read the current game state, as an alternative to simply having a set number. For this reason, the RunTimeValue class is used for every field in an effect class. At the moment, this necessitates a lot of casting and (therefore) error checking, which will need to be streamlined somehow.