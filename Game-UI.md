## Hierarchy of Information

The screen should be laid out according to this hierarchy:

**==MOST IMPORTANT==**

* What can I do? Whose turn is it?
* Cards in my hand
* Cards in play
  * Persistent effects of each card in play
  * Modifiers on each card in play (and their source)
* Point totals (who's winning?)
* Global flags and counters
* Last card played
  * Record of cards that have been played?
* Number of cards in each opponent's hand
* Record of cards in discard
* Number of cards in discard
* Number of cards in deck

**==LEAST IMPORTANT==**

## Table Layout

Key points:
* Opponents will need to be represented in a flexible grid somewhere. It would be too awkward to try to distribute (an arbitrary number of) players around the screen.
  * If it's an opponent's turn, that opponent should be highlighted.
* It might be too hard to display all the Cards In Play at once. Instead, we could show the Player's CIP and 1 opponent's CIP - you can click on the Opponents Grid to select which opponent's CIP to see.
* You might want to see a record of all the cards that have been played / cards in the discard. We'll probably handle this like Slay the Spire. Clicking the Discard brings up an overlay menu of all the discarded cards (in order). Clicking the Most Recently Played section brings up a record of all cards played.
  * It might seem like these would be the same, but not all cards played go into the discard.
  * It would be really nice if the record also somehow indicated the targets, effects, modifiers etc when the card was played (like Hearthstone does, kind of)
* An options button should sit at the top-right or bottom-right of the screen, and should look like a gear or something. It's good to follow conventions.

[[images/table-layout-draft.png|Table Layout Draft]]
