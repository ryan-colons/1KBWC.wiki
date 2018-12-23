# Card Effect Compilation

How to turn a played card into an ordered series of executable commands. This needs to remember to respect control blocks, external modifiers, other effects that could be triggered along the way (maybe more of an execution problem than compilation), and various other issues.

> "Compilation" needs to happen as cards are played (not as they are created), because effects may need to read the current board state to work properly (and then those differences can cascade down to affect other effects).

This informs data structures for card effects and the shape of effect handling code.

### What does an effect look like?
Each card has an ordered list of effects. Effects are objects with fields for specifying how they should be compiled and executed. There are two basic types:
* **Control**: store the 'controlled' effect object, and information for 'controlling' it
  * Loops: how to determine how many times the effect is run.
    * e.g. specify a collection of game items to iterate over (e.g. for each player, for all red cards)
  * Conditions: how to determine whether the effect is run
    * e.g. specify part of the game state to read and compare against a value (or another part of game state to read)
  * Choose X
    * e.g. specify a collection of game items, the number, and the player. That player chooses that number of items from the collection. Return the chosen set.
* **Effect**: run the actual effect
  * Has an input parameter, to receive information from control blocks and preceding effects where relevant.
  * Comes in a variety of different subtypes, with different fields for determining what to do:
    * _Change num_: specify the new number and (somehow) the value to change
    * _Set key_: specify a key-value pair to set (globally usually, maybe elsewhere sometimes??)
    * _Move card_: specify reference to Card object, and destination to move it to (e.g. discard, owning players hand)
    * _Choice_: specify set of items, or set of values, for player to choose from (and return the chosen set to use in the input of another effect)
    * _Alter card_: specify reference to Card object, and tag/keyword to add/remove
    * _Add global listener_: structure for event listeners needs to be decided before this can be designed/implemented
    * _Add global modifier_: structure for modifiers needs to be decided before this can be designed/implemented
  * Has a field determining where this card goes once it is played: discard, destroyed, to player hand, table...
  * There might need to be subtypes of effect, e.g. for persistent vs discarded vs face down cards
    * Discarded: one set of effects is executed, then the card is discarded
    * Face Up: an "on-play" set of effects is executed, then a "persistent" set of effects is set up
    * Face Down: a trigger condition (listener) is associated with a set of effects

**NOTE: Basically all fields need to be able to read the current game state, as an alternative to simply having a set number.**

### Querying Game State

Send a QueryRequest object to the GameController, which handles it and sends back a QueryResult object.

#### Query Request
* Query_Target: tells the GameController where to look
  * _Deck Size_: (int) the size of the deck
  * _Deck Cards_: (list) all cards in deck
  * _Discard Size_: (int) the size of the discard pile
  * _Discard Cards_: (list) all cards in the discard
  * _Table Size_: (int) number of cards on the table
  * _Table Cards_: (list) all cards on table
  * _Player Name_: (string) name of a player
  * _Player Hand_: (list) all cards in a player's hand
  * _Player Points_: (int) a player's score
  * _Player Max Hand_: (int) a player's max hand size
  * _Player Draw Size_: (int) the number of cards a player draws each turn
  * 
