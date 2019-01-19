# 1KBWC

> Caution: Large sections of this wiki may be out-of-date at any time!

This is a project to build an engine for playing a specific variant of **1000 Blank White Cards**. The variant focuses more on game mechanics than most 1KBWC games, which are usually more free-form joke-telling experiences.

This variant has the following features:
* A very basic core ruleset, for determining the flow of the game and win conditions
  * On your turn, you draw 1 card from a deck and may play 1 card
  * The first player to get 100 points wins (-100 points is an immediate loss)
  * Turns go in a clockwise faction (an arbitrarily selected player starts)
  * Cards go into a discard pile once played, unless specified otherwise
* Between games, players can create any new cards they want. Cards are assembled into decks, which are used in play.

## Design Docs
* [Game UI](https://github.com/rycoll/1KBWC/wiki/Game-UI)
* [Card Creation UI](https://github.com/rycoll/1KBWC/wiki/Card-Creation-UI)
* Game Engine (for running each game of 1KBWC)
* [Card Engine](https://github.com/rycoll/1KBWC/wiki/Cards) (for creating, storing, and executing cards)
