Cardshifter is an Online Trading Card Game.

### This document
This document is created to serve three main purposes. Firstly, as an overview and introduction to the Cardshifter project for new contributors. Cardshifter is complicated, and reducing contribution friction is one of the main goals (listed below). Even seasoned contributors might find great use of some higher level documentation than Javadocs and other "code level" writing.

Secondly, this document is meant to serve as a guide for future decision making. Making the implicit explicit will help prevent misunderstandings and make the design more streamlined.

Lastly, this document should answer the question _"Why did we do it this way?"_ in the same way comments and commit messages do for code, but on a higher level.

## Overarching goals
These goals should be the basis of any decision affecting the Cardshifter project.

- **Modifiability** - Players should be able to create their own and modify existing game rules and cards.
- **Expandability** - Contributing to the project should be accessible and fun.
- **Portability** - Cardshifter should be runnable on all major platforms.

# Overview
Cardshifter uses the client-server model. The client is the application a player uses to interact with Cardshifter and is the only direct contact most users will have with the project. The client's main responsibility is UI. The server runs as a non-interactive process responding to network requests and handles the meat of Cardshifter: game rules and game state. The client need not know anything about how the game works - just how to visualize and interact with it.

## Server
The server is divided into three main units. They are referred to in this document as **Server**, **Core** and **Resources**.

- **Server** - Handles connections, users, chat, invites etc. The code resides in the `cardshifter-server` directory.
- **Core** - Handles game state and is the foundation for mods. Takes care of entities, resources and all other things relating to the Entity-Component-System system. The code is split among a couple of directories: `cardshifter-api`, `cardshifter-modapi` and `cardshifter-core`.
- **Resources** - This unit contains the standard mods and accompanying preconfigured decks in addition to some baseline mod interfaces. The resources can be changed on the fly and custom mods can be added to a server locally. Resource files reside in `extra-resources`, `test-resources` and optionally in a configurable server directory.