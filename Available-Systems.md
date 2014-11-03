#ECS Systems#

A number of systems already exist to support the functionality of the base Cardshifter game.  These systems will either `implement` or `extend` one of the following classes: `ECSSystem`, `SpecificActionSystem`, or `SpecificActionTargetSystem`.  In almost all cases, the system is registered to a type of event.  When the `EventHandler` for that event is processed, it will handle the systems in the order that they are registered.

##Format of this List##

The list will be arranged in the following way.  The systems will be divided into 3 sections, one section for each of the three superclasses.  Each system in the list will follow this format:

**The System** - The Registered EventHandlers - _The important Components or Classes involved_

Any time a `ResourceRetriever` is listed in the important classes, an ECSResource component is involved.  

###ECSSystem###

**ReplayRecordSystem** - ActionPerformEvent, GameOverEvent - _ReplayAction_

**CannotUseUnknownCards** - ActionAllowedCheckEvent - _CardComponent, ComponentRetriever_

**OnCreatureDiesDrawCard** - EntityRemoveEvent - _BattlefieldComponent, CardComponent, DrawStartCards_

**UntilEndOfOwnerTurnSystem** - PhaseEndEvent - _Entity_

**AttackDamageHealAtEndOfTurn** - PhaseEndEvent - _BattlefieldComponent, ResourceRetriever_

**AISystem** - ActionPerformEvent, StartGameEvent - _AIComponent_

###SpecificActionTargetSystem###

###SpecificActionSystem###

