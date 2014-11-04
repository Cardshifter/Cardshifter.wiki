#ECS Systems#

A number of systems already exist to support the functionality of the base Cardshifter game.  These systems will either `implement` or `extend` one of the following classes: `ECSSystem`, `SpecificActionSystem`, or `SpecificActionTargetSystem`.  In almost all cases, the system is registered to a type of event.  When the `EventHandler` for that event is processed, it will handle the systems in the order that they are registered.

##Format of this List##

The list will be arranged in the following way.  The systems will be divided into 3 sections, one section for each of the three superclasses.  Each system in the list will follow this format:

**The System** - The Registered EventHandlers - _The important Components or Classes involved_ - Description of what the system does

Any time a `ResourceRetriever` is listed in the important classes, an ECSResource component is involved.  

###ECSSystem###

ECSSystem simply contains `void startGame(ECSGame game);`

**CannotUseUnknownCards** - ActionAllowedCheckEvent - _CardComponent, ComponentRetriever_

**OnCreatureDiesDrawCard** - EntityRemoveEvent - _BattlefieldComponent, CardComponent, DrawStartCards_

**UntilEndOfOwnerTurnSystem** - PhaseEndEvent - _Entity_

**AttackDamageHealAtEndOfTurn** - PhaseEndEvent - _BattlefieldComponent, ResourceRetriever_

**DamageConstantWhenOutOfCardsSystem** - DrawCardFailedEvent - _ResourceRetriever_

**DrawCardAtBeginningOfTurnSystem** - PhaseStartEvent - _DrawStartCards_

**DrawStartCards** - None - _DeckComponent, HandComponent, CardComponent, DrawCardFailedEvent, DrawCardEvent_ 

**LimitedHandSizeSystem** - DrawCardEvent

**MulliganSingleCards** - TargetableCheckEvent, ActionAllowedCheckEvent - _ActionComponent, PlayerComponent, CardComponent, DeckComponent, PhaseController, DrawStartCards_

**RemoveDeadEntityFromZoneSystem** - EntityRemoveEvent - _CardComponent, ZoneComponent_

**GainResourceSystem** - PhaseStartEvent - _ECSResource, ECSResourceMap_

**LimitedActionsPerTurnSystem** - PhaseStartEvent, ActionPerformEvent - _ECSAction, PhaseController_

**PerformerMustBeCurrentPlayer** - ActionAllowedCheckEvent - _PhaseController_

**RestoreResourcesSystem** - PhaseStartEvent - _ECSResource, ECSResourceMap_

**TurnStartSystem** - PhaseChangeEvent - _Phase_

**GameOverIfNoHealth** - ResourceValueChange - _ECSResource, PlayerComponent_

**RestoreResourcesToSystem** - PhaseStartEvent - _ResourceRetriever_

###SpecificActionTargetSystem###

Registered to `TargetableCheckEvent`.

**EffectTargetFilterSystem** - TargetableCheckEvent - _FilterComponent_

**EnchantTargetCreatureTypes** - TargetableCheckEvent - _CreatureTypeComponent, CardComponent, BattlefieldComponent_

**AttackTargetMinionsFirstThenPlayer** - TargetableCheckEvent - _CardComponent, BattlefieldComponent, PlayerComponent, ResourceRetriever, PhaseController_

###SpecificActionSystem###

Registered to `ActionAllowedCheckEvent` and `ActionPerformEvent`.

**DestroyAfterUseSystem** - ActionPerformEvent - _none_

**EntityCannotUseSystem** - ActionAllowedCheckEvent - _Entity_

###Core Systems##

These systems are used by the Core and are not designed to be used for modding.

**AISystem** - ActionPerformEvent, StartGameEvent - _AIComponent_

**ReplayRecordSystem** - ActionPerformEvent, GameOverEvent - _ReplayAction_

**ReplayPlaybackSystem** - StartGameEvent - _AIComponent, PlayerComponent, ActionComponent_ 

**NextStepReplayActionSystem** - ActionAllowedCheckEvent - _static class inside ReplayPlaybackSystem_