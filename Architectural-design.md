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

# Entity Component System
The Entity-Component-System approach (ECS) is commonly used in games where inheritance trees can become a mess. In a card game situation, think about how it would be like to have a `Card`, `CreatureCard`, `NonAttackingCreatureCard`, `EnchantmentCard`, etc... the ECS system is a way of favoring *composition over inheritance*. There are three parts to an ECS:

### Entity

An Entity is *something* in the game. In Cardshifter, it can be a player, a single card, a zone, or even a "neutral" entity. An entity can have any number of components attached to it.

### Component

A Component adds *data* to entities. It can be information about *resources* that the entity has, information about *in which zone* the entity is located, what *actions* can be activated on the entity, *creature type*, *name, description, flavor text...*

### System

In Cardshifter, a system listens for one or more events. It *does* something. This is where the game logic is located.

### Why ECS?
ECS is a way to focus on the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). By using ECS, things are more reusable and can easier be applied to different mods, which improves moddability.

Creatures can attack both other creatures and players. Spells can also targets both creatures and players. [Some spells](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=373539) also includes choosing/targeting a zone. This indicates that creatures, players and zones have something in common - In Cardshifter we chose to make them all *entities*.

You may also be interested in a question about ECS on [Game Dev Stack Exchange](http://gamedev.stackexchange.com/q/31473/20593) (that focuses more on ECS for real-time based games though, in Cardshifter we have chosen to adapt ECS to also work for turn-based games).

# Action System

In many TCGs, a card can have *activated abilities*, for example [Jace, the Mind Sculptor](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=195297). Everything that you can *do* is an *action*. Attack with a card, use your "hero power", activate an ability while the card is in game (or even when it is in your Graveyard like [Acorn Harvest](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=29873)), even ending your turn is an action in most mods (in some games your turn can be automatically ended when you perform another action).

In Cardshifter, there is the concept of *target sets*. Each target set has a range of how many targets you may choose for it. A single Cardshifter action can have multiple target sets. Consider a card like [Cryptic Annelid](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=126141) or [Glimpse the Sun God](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=378385), those cards have multiple *effects* that require targets so it is important to separate which effect has which targets, therefore we have multiple target sets.

# Resource Map

The resource map is a collection of *resources*, where each resource have an *actual* value and a *seen value*. Each resource can have a *resource strategy* set (see [Strategy Pattern](https://en.wikipedia.org/wiki/Strategy_pattern)) that can allow one card to change the resource values for other cards simply by existing, such as having the ability "While this card is in play, all your creatures have +1 health". Whenever the game engine checks how much health a card has, instead of reading the *actual* value it asks the resource strategy for the value. This allows cards to register with the resource strategy to apply changes to the value before the game engine returns something like "this card currently has 5 Health".

# Event System

By *adding and removing, or enabling and disabling* specific event listeners, you can *dynamically alter the rules of the game* (Hello, [Leyline of Punishment](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=205018) and [Colfenor's Plans](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=146581)).

By executing an event to check *if* an action is *allowed*, and then dynamically adding a new Event Listener while the game is running, it is possible to implement effects like "During your next turn, you may not play any cards".