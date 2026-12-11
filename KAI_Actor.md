# KAI_Actor

## Class layout (Interactive):
Note: Right click on the linked nodes to use them.
```mermaid
flowchart TD
A[KAI_Actor]
click A "https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor" "The base NPC class"
A --> B[KAI_Creature]
click B "https://github.com/inkoalawetrust/KAI/wiki/KAI_Creature" "The base class for most NPCs"
B --> C[KAI_Humanoid]
click C "https://github.com/inkoalawetrust/KAI/wiki/KAI_Humanoid" "The base class for smarter NPCs"
A --> D[KAI_BaseVehicle]
click D "https://github.com/inkoalawetrust/KAI/wiki/KAI_BaseVehicle" "The base class for NPC vehicles"
A --> G[KAI_EmplacementNPC]
click G "https://github.com/inkoalawetrust/KAI/wiki/KAI_EmplacementNPC" "The base class for NPC emplacements"
D --> E[KAI_BaseTurret]
click E "https://github.com/inkoalawetrust/KAI/wiki/KAI_BaseTurret" "The base class for turrets attached to NPC vehicles"
```
## Description
_KAI_Actor_ is the base NPC class of the KAI library. It's the class from which all other NPC types inherit from. And only holds behavior that would be applicable for all kinds of NPCs.

## Flags
These are the flags shared by all KAI NPCs.
#### NoTargetPrediction
The NPC will never use [[target prediction]] to lead its' shots ahead of its' target. Even if it uses [[the code required|Misc and utility functions#velinterceptex]] [[for that|Misc-and-utility-functions#aimattarget]]
#### MovesWithVelocity
The actor only moves by propelling itself with real momentum, like players do. Used to mark such KAI NPCs for the target prediction code to treat them differently, does nothing else by default.
#### IgnoreOrders
The actor ignores calls to [[SetNPCOrder()|AI-functions#SetNPCOrder]] entirely.
#### IsFlyer
This actor is marked as a flying KAI NPC, doesn't do anything on its' own besides also being something that [[IsFlying()|KAI_CheckFunctions#IsFlying]] checks for. But should be used (In conjunction with +FLOAT, since that's what both GZDoom and other mods use to detect if something flies) to mark NPCs as such. If you are not overriding the stock flight to replace it with something that uses [[TryMove()|https://zdoom.org/wiki/TryMove]], make sure to also mark your actor as +MovesWithVelocity!
#### CustomFlyer
Enabling this flag makes all [[KAI_MoveTowards()]] calls with the KMT_3D flag passed use the [[CustomFlyingMovement()|Virtual-functions#CustomFlyingMovement]] virtual. Allowing you to add unto or override the flying logic of the actor entirely.
#### NoWanderVirtual
Makes [[KAI_Wander()]] never call [[OnWander()|Virtual-functions#OnWander]]. May help with optimization.
## Properties
These are the properties shared by all KAI NPCs.
#### ThreatLevel
The NPCs' threat level, used by the [[threat assessment]] system to determine how dangerous an NPC is. Non-KAI actors can also get a threat level using the [[KAI_DataToken]] item.
#### ThreatLevelThreshold
Specifies a threshold for a [[threat level|https://github.com/inkoalawetrust/KAI/wiki/AssessThreatLevel()#threat-levels]], you can use this property to make your NPC perform a special action if another actors' threat level is at or above this level. Like using different attacks. Used by [[KAI_LandVehicleChase()]] to make vehicles drive away from NPCs at or above this threshold.
#### Inaccuracy
A Vector3 variable that specifies the radius of a box in each axis. In which the actors' aim will randomly vary within while [[target prediction|Misc-and-utility-functions#aimattarget]] is enabled. The actor slowly moves to the inaccurate position over time, and once within a tenth of the distance or less of it, a new random position within this box will be set for it to move to. In short, this function allows you to add inaccuracy to actors with predictive aiming.
#### InaccuracyFrequency
Determines how fast the actors' aim shifts between inaccurate positions. Default is 0.1.
#### ActorFollowDist
Doesn't necessarily do anything on its' own. But can be used to set a distance threshold which if lower (Or higher) changes the behavior of the NPC when following an actor in some way, like making them start going away from who they're following to avoid overcrowding.
#### FlightAcceleration
Used by [[flying NPCs|KAI_MoveTowards()#KMT_3D]], the flyers' velocity is incremented by this amount for every KAI_MoveTowards() call until the speed limit (The actors' built-in speed property) is reached. Default is 1.25.
#### FlightDeceleration
Used by [[KMT_3D|KAI_MoveTowards()#KMT_3D]] to decelerate the actor per step when it's generally moving too fast, or when it's not moving towards the desired position. Default is 1.25.
#### FlightWrongDirFactor
Also used by [[KMT_3D|KAI_MoveTowards()#KMT_3D]], this property functions as a multiplier specifically for how much the actor should brake when going the wrong way, independent of other logic that uses _FlightDeceleration_. Therefore it can be used if you want a flyer to brake even harder when going the wrong way than they otherwise would. Or set to 0 if you effectively want to turn [[that logic|Movement-functions#KMT_3D_DecelWrongVector]] off without writing custom flight logic. Default is 1 (Use the full _FlightDeceleration_).

### Deflection properties
These properties are used to set parameters for how deflectable KAI projectiles should deflect off of the actor.
#### DeflectionChance
The chance of the projectile deflecting from the actor from 0 (Never) to 255 (Always).
#### DeflectDamageFactor
The multiplier by which the projectiles' damage is affected if it deflects. i.e at 0.5 the projectile will only do half its' normal damage upon deflection
#### DeflectSlowDownFactor
Ditto, but for the velocity of the projectile, i.e at 0.5 the projectile will only fly away half as fast post-deflection
#### DeflectionFunnel
The maximum and minimum random bounds by which the projectile is deflected back on the X and Y axes. This is a vector4, where XY are the minimum and maximum X bounds respectively, and ZW the Y bounds.

## Variables
These are the variables that are shared by all KAI NPCs, excluding properties.
#### CurrentOrder
**Type:** Integer
The current order followed by the NPC, should only be changed with [[SetNPCOrder()|AI-functions#SetNPCOrder]]
Below is a list of all the built in-order enumerations (AKA the available orders.)
* ORDER_NONE = 0: The NPC isn't following any order at all, the default order type for NPCs.
* ORDER_FOLLOW = 1: The NPC is supposed to be following someone, most likely the player.
* ORDER_STAY = 2: The NPC is just sitting in place when idling (Or even when fighting or something). Does nothing on its' own, so you can assign custom behavior to your NPCs when this order is set.
* ORDER_WANDER = 3: The NPC is just wandering around, most likely when idle. Does nothing on its' own, so it's up to you to assign behavior when this order is on. Perhaps by calling [[KAI_Wander()]] in the NPC's Idle: or See: state if CurrentOrder == ORDER_FOLLOW.
* ALLORDERS: A special enumeration whose value is whatever the maximum amount of orders in the _NPCOrders_ enum is. Used to loop the orders around if SetNPCOrder() is called with _Increment_.
#### SpriteFrameIndices
**Type:** Enum

This is a useful enum for translating [[sprite frame numbers|https://zdoom.org/wiki/Structs:State#Fields]] like the _frame_ variable in all actors into frames, for example instead of doing `frame = 12;` and trying to remember what frame letter that corresponds to, you can just do `frame = FRAME_M;` instead, which is used for reading an actors' sprite frame or dynamically altering it. The enum has FRAME_# for all english letters in alphabetic order, and the special _[ / ]_ are FRAME_BRACKETOPEN, FRAME_SLASH, and FRAME_BRACKETCLOSE.
#### AttackStates
**Type:** [[Dynamic array|https://zdoom.org/wiki/Dynamic_arrays]]

This is an array that stores all of the attack [[states|https://zdoom.org/wiki/Structs:State]] of a KAI NPC. This is useful for NPCs that have multiple attack states that can't all be stored in the native _MissileState_ and _MeleeState_ variables. However, it is not a replacement for them, since they are still used by native and KAI code like [[NewChaseDir()'s monster back for example|https://sourcegraph.com/github.com/ZDoom/gzdoom/-/blob/src/playsim/p_enemy.cpp?L1044-1070]]. Currently, it is mostly used by [[KAI_BaseTurret]]'s turret traverse code.

Here is an example of how to assign attack states, from the PostBeginPlay() of the [[Military Vehicle Packs'|https://github.com/inkoalawetrust/Military-Vehicles-Pack/]] APC:
```php
	Override Void PostBeginPlay ()
	{
		TurretOffsets = (0.1,0,4.25);
		Super.PostBeginPlay();
		
		MissileState = FindState ("DeployMarines");
		AttackStates.Push (FindState("DeployMarines",True));
		AttackStates.Push (FindState("SpawnLoop",True));
		AttackStates.Push (FindState("EndDeploy",True));
	}
```
#### LastEnemyPosition, CurrentEnemyPosition
**Type(s):** [[Vector3|https://zdoom.org/wiki/ZScript_variables#Types:~:text=Vectors%20(Vector2%2C%20Vector3%2C%20Vector4)]]

These 2 variables store the positions of the NPCs' current target pointer, _LastEnemyPosition_ stores last ticks' position, and _CurrentEnemyPosition_ stores the targets' position in the current tick. These variables are used by the [[target prediction]] code.
#### NextMovePos
**Type:** [[Vector3|https://zdoom.org/wiki/ZScript_variables#Types:~:text=Vectors%20(Vector2%2C%20Vector3%2C%20Vector4)]]

The coordinates to the next position the NPC should move too, used by [[KAI_Wander()]] and [[KAI_MoveAway()]]. If [[not null|https://github.com/inkoalawetrust/KAI/wiki/KAI_Math#isemptyvector3]], then those two functions will make the NPC move to this position before finding a new one.

#### NewPosStepCount
**Type:** Integer

How many steps the actor has taken before NextMovePos is reset, so the NPC will get a new point to move to. Used by [[KAI_Wander()]], [[KAI_MoveAway()]] and [[KAI_VehicleRetreat()|Vehicle functions#kai_vehicleretreat]] in case actor gets stuck trying to reach one position.

#### KAIHandler
**Type:** [[Pointer to KAI_EventHandler|KAI_EventHandler]]

A pointer to the libraries' event handler. Used to access the handlers' data (e.g the projectile array) and methods, without having to perform the expensive [[Find() operation|https://zdoom.org/wiki/Events_and_handlers#:~:text=native%20Find(class%3CStaticEventHandler%3E%20type)]] every time. Instead, KAI NPCs cache this pointer to the handler once in PostBeginPlay().
#### OldAngle
**Type:** Double

The angle the actor was facing at in the last tick.
#### InaccuracyOffset
**Type:** Vector3

The current ([[Interpolated|KAI_Math#lerpvalue]]) inaccurate position that is added to the actors' [[aiming|Misc-and-utility-functions#aimattarget]]. These coordinates are relative to the targets' current position, and added on top of it as noise, to make the actor have imperfect aim.

#### NextInaccuracyOffset
**Type:** Vector3

The relative position that _InaccuracyOffset_ is interpolating towards over time. Once the two vectors are within a tenth of the original distance or less of each other, this vector is update to a new random value based on the _Inaccuracy_ property.

#### Hazards
**Type:** Dynamic array

Stores [[HazardInfo]] entries to each hazard that the NPC is currently keeping track of. Given by the threats to the NPC. Can be iterated through to determine what to do with this information, e.g what threats to flee from

#### Groups
**Type:** Dynamic array

Stores pointers to all the [[groups|KAI_NPCGroup]] that the NPC is a part of, useful to actually allow KAI NPCs to read group data and make decisions like if they should follow the group leader, if they should react to certain members being near them, etc.

## Functions
- [[Virtual functions]]
- [[AI functions]]
- [[Movement functions]]
- [[Chase functions]]
- [[Check functions|KAI_CheckFunctions]]
- [[Misc and utility functions]]