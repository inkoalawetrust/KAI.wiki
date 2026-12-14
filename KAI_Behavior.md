Parent class: [[Behavior|https://zdoom.org/wiki/Classes:Behavior]]

## Description
The base class that behaviors using KAI inherit from, it includes the [[KAI_CheckFunctions]] mixin. If you are using KAI, it's best to inherit your behaviors from here instead of the native behavior class, since this also allows BehaviorIterators to find all KAI behaviors in an actor.

## Variables
#### SpawnTime
**Type:** Integer

The tick that the behavior was created in. Registered in Initialize(), but keep in mind it is not reset in Reinitialize() unless you make it do so.

## Functions
### GetAge()
#### Function:
Returns how many ticks the behavior has existed for.