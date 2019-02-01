# Card Creation UI

## Front-end Design

The card creation interface will have to be quite complicated. In particular, it may require a lot of shifting between different views and screens.

Key points from Steve Krug's _Don't Make Me Think_:
* Use conventions
* Use visual hierarchies
  * important things are more prominent
  * logically related things are also related visually
* Minimise noise, including instruction text (people don't like to read instructions, and will try to skip ahead anyway)
* Clicks should not be hard choices
* Clear, consistent navigation where context is always clear
  * breadcrumbs, persistent navigation headers/buttons, tabs (follow conventions!)
* Try to help users
  * common tasks should be really easy
  * save time for people when possible (with autofilling, default values, autosaving and remembering...)
  * multiple ways to do things - don't force the users to format themselves strictly
  * make it easy to identify errors and recover from them

## Back-end Design

Somehow, the engine needs to translate player input into CardEffect objects. For convenience, and to reduce coupling, it would also be good if there was a way to translate CardEffects into UI options to present to the player.

#### EffectData Class
* Name of effect
* Description of effect
* List of fields (enums for the different types of input that could be needed: Number, Condition, Player, List, Card, String)
* Does this take sub-effects? (i.e. is one of this CardEffect's fields a List<CardEffect>?)

Every CardEffect has a static `GetEffectData()` method. When putting the Card Creation UI, call all of these methods and add the EffectData to a list. This allows players to select which kind of effects they want, and the UI can present the appropriate information and input fields.

We still need to translate back from player input to CardEffects.
* Sometimes, this is as simple as calling `handleInput()` with the input options as parameters.