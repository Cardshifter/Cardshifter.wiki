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

# Mods
A mod is a a playable game based on the Cardshifter platform. Examples are Cyborg-Chronicles and Mythos. Mods are sometimes referred to as _game types_.

Mods integrate with code in `cardshifter-modapi` and `cardshifter-core` to define the cards and rules for a game.

## Mod interface history
There have been several mod interfaces before the current Groovy one. These have all been tried and superseded for one reason or another. 

In the beginning mod were regular Java projects loaded dynamically from JAR files. The team wanted modding to be more accessible and discarded this approach as Java is a quite complex language for a beginner.

There were plans to support modding in Lua, but they were discontinued when JavaScript was introduced as a modding interface. This was never quite finished before Groovy came into the mix. It quickly became apparent that Groovy's DSL capabilities were very powerful and could be read almost as plain English.

## Groovy mods
The entry point for a mod is a `Game.groovy` file. This file defines the base rules (number of players, who can play what card etc) and can link to other source files. Groovy mods can also contain `.cardset` files which only include card definitions.

## Basic concepts

#### Card
A card is an entity in a certain _zone_. It usually has a name and other attributes and resources attached to it like mana cost or health.

#### Resource
A resource is an integer value attached to an entity. Player entities usually have a `HEALTH` resource, while card entities might have `ATTACK` and `SICKNESS`. Resources do not do anything in and of themselves, but can be used when defining  mods' rules.

Resources usually have all caps names.

#### Zone
A zone is a collection or container of cards. Examples are `Battlefield` and `Hand`. `Cards` is a special zone containing all defined cards.

#### Action
Entities can perform action to interact with the current game state. This is usually `Play`, `Attack` etc performed by player entities.
