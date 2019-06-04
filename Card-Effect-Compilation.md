# Card Effect Compilation

How to turn a played card into an ordered series of executable commands. This needs to remember to respect control blocks, external modifiers, other effects that could be triggered along the way (maybe more of an execution problem than compilation), and various other issues.

> "Compilation" needs to happen as cards are played (not as they are created), because effects may need to read the current board state to work properly (and then those differences can cascade down to affect other effects).

This informs data structures for card effects and the shape of effect handling code.

## What does an effect look like?
Each card has an ordered list of **instructions**, represented in bytecode. During execution, instructions are pushed onto a stack, and taken off incrementally. When an instruction is read from the stack, some corresponding code is run. Effects are chunks of instructions, put together in a deliberate way.

## Effect Types

| Effect Name        | Description                        |
|--------------------|------------------------------------|
|Loop                | Do bytecode X times                | 
| HEAD | INT (num times) | BYTES | ENDLOOP |
|Forloop    | Iterate bytecode for each item in list | 
|Add to Hand         | Adds a card to a player's hand     | Player (int), Card (int)                 |
|Set Points          | Set a player's score               | Player (int), Int                  |
|Set Max Hand Size   | Set a player's max hand size       | Player (int), Int                  |
|Set Draw Size       | Set a player's draw per turn       | Player (int), Int                  |
|Set Win Condition   | Set a player's win condition       | Player (int), Condition            |
|Send To Hand        | Put a card in a player's hand      | Card (int), Player (int)   |
|Discard             | Put card in discard                | Card (int)          |
|Destroy             | Destroy a card                     | Card (int)           |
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
|Roll Dice           | Roll a 1DX and return result       | Int                 |
|Shuffle Deck        | Shuffle deck                       |                              |
|OOE                 | Out of engine                      | String (message), Type (return type) |