Cardshifter is an Online Trading Card Game.

### This document
This document is created to serve three main purposes. Firstly, as an overview and introduction to the Cardshifter project for new contributors. Cardshifter is complicated, and reducing contribution friction is one of the main goals (listed below). Even seasoned contributors might find great use of some higher level documentation than Javadocs and other "code level" writing.

Secondly, this document is meant to serve as a guide for future decision making. Making the implicit explicit will help prevent misunderstandings and make the design more streamlined.

Lastly, this document should answer the question _"Why did we do it this way?"_ in the same way comments and commit messages do for code, but on a higher level.

- **Modifiability** - Players should be able to create their own and modify existing game rules and cards.
- **Expandability** - Contributing to the project should be accessible and fun.
- **Portability** - Cardshifter should be runnable on all major platforms.

# Overview
Cardshifter uses the client-server model. The client is the application a player uses to interact with Cardshifter and is the only direct contact most users will have with the project. The client's main responsibility is UI. The server runs as a non-interactive process responding to network requests and handles the meat of Cardshifter: game rules and game state. The client need not know anything about how the game works - just how to visualize and interact with it.

## Server
The server is divided into three main units. They are referred to in this document as **Server**, **Core** and **Resources**.

#### Server unit
The server unit listens for messages and acts upon them by starting a game, sending an invitation to another client, broadcasting a chat message etc. The code resides in the `cardshifter-api` and `cardshifter-server` directories.

#### Core unit
Handles game state and is the foundation for mods. Takes care of entities, resources and all other things relating to the ECS system (described below). The code is contained in the `cardshifter-modapi` and `cardshifter-core` directories.

#### Resources unit
This unit contains the standard mods and accompanying preconfigured decks in addition to some baseline mod interfaces. The resources can be changed on the fly and custom mods can be added to a server locally. Resource files are found in `extra-resources`, `test-resources` and optionally in a configurable server directory.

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
The Entity-Component-System approach (ECS) is commonly used in games, where inheritance trees can become a mess. In a card game situation, imagine having `Card`, `CreatureCard`, `NonAttackingCreatureCard`, `EnchantmentCard`, etc... The ECS system is a way of favoring *composition over inheritance*.

Cardshifter's implementation of ECS can be found in the `cardshifter-modapi` module.

#### Entity
An Entity is *something* in the game. In Cardshifter, it can be a player, a single card, a zone, or a "neutral" entity. An entity can have any number of components attached to it.

#### Component
A Component adds *data* to entities. It can be information about *resources* that the entity has, information about *in which zone* the entity is located, what *actions* can be activated on the entity, *creature type, name, description, flavor text...* A component's data is accessed from various systems.

#### System
In Cardshifter, a system listens for one or more events. A system *does* something. This is where the game logic is located.

A simple example is `RemoveDeadEntityFromZoneSystem`, which listens for `EntityRemoveEvent`s and removes card entities from their current zone when the event is triggered.

### Why ECS?
ECS is a way to focus on the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle). By using ECS, things are more reusable.

Creatures can attack both other creatures and players. Spells can also targets both creatures and players. [Some spells](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=373539) also includes choosing/targeting a zone. This indicates that creatures, players and zones have something in common - In Cardshifter they are all *entities*.

[This question](http://gamedev.stackexchange.com/q/31473/20593) on Game Dev Stack Exchange explains ECS very well.

## Action system

In many TCGs, a card can have *activated abilities*, for example [Jace, the Mind Sculptor](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=195297). Everything that you can *do* is an *action*. Attack with a card, use your "hero power", activate an ability while the card is in game (or even when it is in your Graveyard like [Acorn Harvest](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=29873)). Even ending your turn is an action in most mods.

#### Target set
Each target set has a range of valid number of targets. A single Cardshifter action can have multiple target sets. Consider a cards like [Cryptic Annelid](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=126141) and [Glimpse the Sun God](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=378385): they have multiple effects that require targets.

## Event system
By adding and removing, or enabling and disabling specific event listeners, you can *dynamically alter the rules of the game*. [Leyline of Punishment](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=205018) and [Colfenor's Plans](http://gatherer.wizards.com/Pages/Card/Details.aspx?multiverseid=146581) are good examples of cards where is this useful.

Because checking if an action is allowed can be implemented as an event, it's possible to dynamically change those rules by adding a new event listener. This opens up the possibility for effects like *"During your next turn, you may not play any cards"*.

## Resource map component
A resource map is a collection of *resources*, where each resource have an *actual value* and a *seen value*. Each resource can have a *resource strategy* set that modifies the *seen value* of the resource (see [Strategy Pattern](https://en.wikipedia.org/wiki/Strategy_pattern)).

For instance, a resource strategy might change the resource values for other cards while its entity is alive, e.g. *"While this card is in play, all your creatures have +1 health"*. Whenever the game engine checks how much health a card has, instead of reading the *actual* value, it asks the resource strategy for the *seen value*.

# Groovy core
This part of the project defines the delegates and helper classes for interfacing between the mod API and the Cardshifter DSL (Domain Specific Language). This code can be found in the `com.cardshifter.core.groovy` package. There's a comprehensive DSL guide [on groovy-lang.com](http://docs.groovy-lang.org/docs/latest/html/documentation/core-domain-specific-languages.html) if you're not familiar with Groovy DSLs.

### Delegates
The Groovy core code makes heavy use of delegates for evaluating the DSL. Take `ZoneDelegate` for instance. This is the class that evaluates cardset files, which is were cards are defined. Creating a card is as simple as `card('Name') {...}`, where each instance of `card` behind the scenes invokes the `card` method of `ZoneDelegate`. This method, in turn, evalutes the contents of `{...}` inside another delegate, `CardDelegate`.

This use of nested delegates provides a flexible system with reusable parts. `FilterDelegate` evaluates a set of filter rules like `creatureType` or `ownedBy`. This delegate is used by action's `allowFor`, effects like `heal` and `damage` and `whilePresent` effects. The filter syntax is the same in all of these cases.

## GeneralSystems
This class is important as it injects methods into base classes like `Entity` and `CardDelegate`. For instance this adds a `getName()` method to `Entity` which enables accessing any entity's name as simple as `entity.name`.

## GroovyRunner
This is the entry point of a Groovy mod, extending `ECSMod`. This class is responsible for loading the mod's `Game.groovy` starting to execute it. It can also run a mod's test suite by executing its `test.groovy` file.

`Game.groovy` is invoked with `GroovyMod` as delegate, while `test.groovy` is invoked with `TestDelegate`. This is where the magic starts to happen.
