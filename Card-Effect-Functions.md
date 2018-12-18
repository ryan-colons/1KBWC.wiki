# Card Effect Functions

Ultimately, card effects need to be built from a set of primitive [commands](http://gameprogrammingpatterns.com/command.html). We have to anticipate every basic thing that a player might want a card to do.

> NOTE: Some things just aren't going to be supported. It will always be possible to think of something that is completely outside the possible verbs, and it usually won't be worth rewriting the game code for *one* new verb.

This page concerns the player-facing, semantic aspects of card effects. These effects might be composed of smaller, reusable functions on the backend. These effects are primitive in the sense that they are the small "Effect" units that are presented to the player. Implementation notes are discussed [here](https://github.com/rycoll/1KBWC/wiki/Card-Effects).

## Basic Effects

* **Applied To Players**
  * Increment / Set point total
  * Set win condition
  * Increment / Set max hand size
  * Increment / Set draw per turn
  * Set "personal" variables (e.g. _Target player is now "sticky"_)
  * Add "personal" event listeners (e.g. _At the start of your next turn..._)
* **Applied To Cards
  * Discard
  * Destroy
  * Put in a player's hand
  * Add/remove tags
  * Add/remove keywords
  * Add "local" variables (e.g. _Put two 'Lava Tokens' on a card in play_)
  * Add "local" event listeners (e.g. _When this is discarded..._)
  * Add/remove/alter effects
  * Trigger (for cards with triggers, i.e. face-down cards)
* **Alter Game State**
  * Add global modifiers (e.g. _Add 10 to all..._)
  * Add event listeners (e.g. _Whenever..._)
  * Set global variables (key-value pairs) 
    * flags (bools / enums)
    * counters (numbers)
  * Set the turn order (clock-wise vs counter-clockwise)
  * Set who's turn it is
* **Out of Engine**

