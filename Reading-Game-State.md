# Querying Game State

Send a QueryRequest object to the GameController, which handles it and sends back a QueryResult object.

## Query Request
* **Query**: abstract class with a "Run" method implementation. This method returns a QueryResult, which contains an object representing the requested information.

|Query              |type |description          |requirements|
|-------------------|-----|---------------------|------------|
|_Flag_             |object| a global flag/counter value|Key target ref|
|_Deck Size_        |int | the size of the deck |
|_Deck Cards_       |list| all cards in deck    | Filter / 2nd query
|_Discard Size_     |int | the size of the discard pile|
|_Discard Cards_    |list| all cards in the discard| Filter / 2nd query
|_Table Size_       |int | number of cards on the table|
|_Table Cards_      |list| all cards on table| Filter / 2nd query
|_Players_          |list| all players| Filter / 2nd query
|_Player Name_      |string| name of a player| Player target_ref
|_Player Hand_      |list| all cards in a player's hand| Player target_ref
|_Player Points_    |int| a player's score| Player target_ref
|_Player Max Hand_  |int| a player's max hand size| Player target_ref
|_Player Draw Size_ |int| the number of cards a player draws each turn | Player target_ref
|_Card Name_        |string| name of a card| Card target ref
|_Card Tags_        |list| all tags on the card| Card target ref / 2nd query
|_Card Keywords_    |list| all keywords on the card| Card target ref / 2nd query
|_Card Flags_       |dict| dictionary of flags/counters on card| Card target ref / 2nd query

* **Target_Ref**: (object) used by Run() to figure out exactly which piece of game state to read.
  * e.g. if you are querying _Player Name_, you need a reference to the player whose name you want
  * alternatively, this can be a key (string) for looking up a flag/counter in a dictionary
* **Filter**: (class) specify a condition for excluding items from the queried set
  * e.g. when querying _Players_, you might only want to include players with more than 50 points.

> _Returning a collection_: sometimes you want to return a collection (filtered or unfiltered) to use in another effect (e.g. to iterate over in a for loop). If the _Query Target_ returns a collection, and no _Secondary Query_ is specified, the query will return the collection.

* **Secondary query**: (class) if _Query.Run()_ returns a collection, you can set a _Secondary Query_. This can return:
  * _Size_: (int) the size of the collection (after the filter)
  * _List_: (list) the filtered collection, as a list
  * _Item_: (object) an item from the collection, to be used in an effect or another query
    * **FOR NOW, let's assume you always just want a _randomly chosen_ item, rather than specifying another filter or something**
    * Other options for choosing an item include: sort by a field and return most/least, first item to meet some criterion, ...