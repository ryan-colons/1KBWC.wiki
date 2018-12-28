# Cards

Each card has a set of [Effects](https://github.com/rycoll/1KBWC/wiki/Card-Effect-Verbs). Effects are [executable actions](https://github.com/rycoll/1KBWC/wiki/Card-Effect-Compilation). Ultimately, when a card is played, a set of associated code blocks need to be run.

### Three Major Types of Card
We can think of three major types of card. This is already cutting down the possibility space a bit for card creation, but we have to start somewhere! I don't think these basic assumptions remove too much fun.
* Discard On Play
  * what you would think of as the normal mode of card play
  * the card has a set of effects. For each effect, targets and modifiers are determined, and the effects are executed. Then the card goes into the discard pile.
* Stays In Play - Face Up
  * this card stays on the table and has a persistent effect until removed
    * e.g. it could add modifiers when other cards are played, or gain the owning player points every turn
* Stays In Play - Face Down
  * this card has a triggered effect: it listens for some triggering event, then has a set of effects that are executed immediately

### Making Cards
* **Effects**: what basic functions will be performed?
  * executable actions (e.g. target player draws 2 cards and loses 20 points)
* **Targeting**: what will be affected?
  * when creating the card, specify a range of valid targets
  * different targets have different effects that can be applied to them. For example, only players can gain/lose points, and only the deck/discard can be shuffled. You can't shuffle a player.
* **Out-Of-Engine Effects** (OOE)
  * sometimes you want something fun or interesting that the engine could not execute (e.g. give 20 points to the oldest player).
  * in these cases, the engine pauses while the players resolve the card text.
  * the OOE might "return" a result, entered by a player after resolution, that is then used by the engine for some straightforward effect. The input field for this return value would depend on the value's type.
    * e.g. enter an integer for "How many vowels in your name", tick a checkbox for "Can you roll your tongue"
* **Effect Control**
  * basic logic tools to help you make cards just right: loops, if statements, case statements (maybe), set variables for other parts of the card to use
  * e.g. *Each player loses 5pts* ---> *For each player, that player loses 5pts*
* **On-going Effects**: cards that apply effects which persist
  * probably all face-up cards use this, but also discard-on-play cards that change up the rules permanently (e.g. *From now on, all red cards are worth double points*)
  * possible implementation: keep a list of modifiers, and check them when anything happens in case they are applicable. Different kinds of modifiers could be kept in different buckets, to ease search for relevance.
* **Event Listeners**
  * sometimes you want an effect with something like _Whenever you draw a card..._
  * this could be implemented as a straightforward effect. The effect adds a listener to a global collection of listeners, each with a trigger and set of effects (and maybe some other fields, like when to remove it).