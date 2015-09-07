On this page you will find information about our releases and upcoming features. Please note that this is not (yet) a roadmap and features are listed in an arbitrary order.

#### Releases

##### Alpha - 0.6.1

During the development of this release a new client has sprung up in its own repository. Say hello to [the web client](https://github.com/Cardshifter/HTML-Client)! A version of this client is hosted at [play.cardshifter.com](http://play.cardshifter.com/).

- Improved UI of the LibGDX client
- Documented cardshifter-api
- Added Greek and Hindu cardset for Mythos
- Added effects to Cyborg-Chronicles Bio cardset
- Tweaked cards
- Added lots of explaining comments to groovy files
- Changed cardset files to use the `.cardset` extension
- Added support for card images with `imagePath`
- Added mana upkeep cost override for Mythos with `manaUpkeep`
- Changed syntax for enchantments ([docs](https://github.com/Cardshifter/Cardshifter/blob/d7fa137b633dde21f72f49432e9205748dd2bcf6/Documentation/3-%20Card%20Library%20-%20Spells.md#enchantments))
- Added rules for user names (see [this issue](https://github.com/Cardshifter/Cardshifter/issues/354))
- Fixed server bugs
- Removed the `cardshifter-console` module once and for all

##### Alpha - 0.6 The *Groovy* release!

- Added support for Groovy-based modding, which makes it a lot easier to create your own mods! See the provided mods for examples.
- Added support for several card effects and triggers, with the Groovy-based modding.
- Added a new mod, "Mythos"
- Added a [modding guide](https://github.com/Cardshifter/Cardshifter/tree/master/Documentation) to help new modders get started.
- Changed the layout in JavaFX
- Did a major clean-up of unused and/or redundant code. 

##### Alpha - 0.5

- Added support for cards with effects and abilities
- Added some cards with various effects and abilities
- Enhanced Deck Builder
- Improved AI Decks
- Server uses a modloader to load mods in a directory on startup
- GUI Improvements
- Added replays
- Changed names of game types
- Added security manager to Server

##### Alpha - 0.4

- Added a Deck Builder to the multiplayer client
- Added date-time stamp to lobby chat messages
- Improved Server stability
- Added support for a new game mode, where damage is persistent on each turn
- Various client improvements
- New AI: AI Fighter
- Changed game balance by making new cards

##### Alpha - 0.3

- Added a lobby when playing multiplayer
- Added a launcher that can launch both the stand-alone client and the multiplayer version.
- Improved the GUI
- Added a mulligan functionality to exchange individual cards when game starts
- Various bug-fixes
- Improved AIs. More AIs to choose from

##### Alpha - 0.2
This will be our second release where the intention is to have the networking working, it will feature the following changes over 0.1:

- Some bug fixes in our Cardshifter game rule implementation.
- A server
- A GUI client that can connect to the server

##### Alpha - 0.1
This will be our first release where we intend to have a game that is working to some intent, features will include:

- Full implementation of our Cardshifter game rules.
- A playable console version of the game, where you can play both players.
- A playable version with a graphical user interface, where the opponent is a simple AI-driven bot.

This release will not feature a game client that is connected to the server and it will not be polished, it is an alpha version.

#### Upcoming features

We have a lot of features planned for future releases, this is a non-exhaustive list of them:

- Extensive logging such that the game can be replayed.
- A polished graphical interface.
- Option to create custom cards.
