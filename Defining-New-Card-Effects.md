# Card Effect Definition

What is the process for defining a new card effect?

## **1. Control**
_Run the effect multiple times, or only under some conditions, or... etc_
### Loops
* Need to select a collection to iterate over, or a number to use as a counter, or a boolean function to evaluate (while).
### Conditions
* This requires a "read-only" targeting phase, so you can look at the game state and evaluate some condition.

## **2. Targets**
_What will be effected?_
### Players
* Select the current player, an array of the current player's opponents, or an array of all players
* Hand
  * Array of cards
  * Max size
* Points
* Win Condition (function that returns a boolean)
* Player's cards in play
* Player's draw per turn
### Cards in Play
* Get an array of all the cards in play
### Global Flags and Counters
* Keep a single dictionary to store special "table-wide" variables. ("stench" is the prototypical example)
### Deck / Discard
* Get the deck / discard. Both are collections of cards.

## **3. Effects**

_What actually happens? Different effects are available based on what you have chosen to target..._

`NOTE: "Transitive" effects may require an extra targeting step(s).`
### Array
* Iterate over it with a foreach loop (this might auto-restructure as if you have chosen to use a loop in the Control Step.
* Choose an item... 
  * at a specific index
  * that meets a specific criterion (this might be the first item that fulfills a check, or you could sort the items by some property and take the first/last)
  * once an item is chosen, repeat step 3 on that item. This might restructure as if you had selected the item in the Targeting Step.
### Number
`NOTE: Math operations might require more "read-only" table targeting to get appropriate variables.`
* Increment / decrement
* Set
### Card
* Discard (put into discard), or Destroy (remove from game)
* Put into hand (requires another targeting step)
* Modify - change effects / numbers / tags / etc somehow
### Flag
* Set (in a predefined, type-checked way)

## **4. Set variable**
_At the end of an effect, you might want to set a local variable, for other effects on the same card to use._