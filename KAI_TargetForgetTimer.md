Parent class: [[KAI_Behavior]]

## Description
> [!IMPORTANT]
> This behavior does not reset the timer if the Target is heard again, since I don't think there's any way to actually do that.

> [!NOTE]
> The timer also decrements even if there's no target pointer at all.

A simple timer that decrements for every tick that the Owner's target pointer is out of sight. Once it reaches zero, the Owner forgets their target. The time limit can be defined by _SearchTime_. The timer is also frozen if its owner is, and can also be separately frozen by turning on _Freeze_. Also accounting for if the owner has [[+LOOKALLAROUND|https://zdoom.org/wiki/Actor_flags#LOOKALLAROUND]].

## Variables
#### SearchTime
**Type:** Integer

How many ticks the target can be out of sight before being forgotten. Keep this to zero will simply give the Owner the object permanence of a baby.

#### StayState
**Type:** StateLabel

The state label to jump to. Used by the _FTF_STAYONFORGET_ flag.

#### SightParams
**Type:** [[LookExParams struct|https://zdoom.org/wiki/Structs:LookExParams]]

Passes custom properties to the behaviors' [[IsVisible()|https://zdoom.org/wiki/IsVisible]] call. Supports _mindist_, _maxdist_, and _fov_.

#### SightInterval
**Type:** Integer

Only call IsVisible() every _SightInterval_ tics, could help by spreading the overhead of many actors using this behavior across multiple ticks. Such as by simply using RNG or some smarter load balancing code.

#### Freeze
**Type:** Boolean

When enabled, the behavior doesn't tick. Obviously this is useful for cases like if you want the timer to stop during the Owner doing some fancy scripted event or something.

#### Flags
**Type:** Enum field

The flags that determine the behavior of the timer:
- FTF_STAYONFORGET: If the Owner is a KAI actor, and they have their current order set to ORDER_STAY. Then once the timer runs out and their forget their target, they will either go to the specified _StayState_ label, or fall back to going to their _SpawnState_ if _StayState_ is _null_.

#### Timer
**Type:** Integer

How many tics the Owner's target has been out of sight before being forgotten.

#### LastSeenPos
**Type:** Vector3

The location the Owner's target was last seen. Doesn't update if the Owner heard a target without seeing them.

#### HadTargetLastTick
**Type:** Boolean

Self explanatory. Used to handle resetting the timer if the Owner heard an enemy without seeing them.

## Virtual functions
### Reinitialize()
This is a virtual built into Behavior. Here it is effectively the "forget target" method. So to prematurely make an actor forget their target, simply call Reinitialize() on their KAI_TargetForgetTimer instance.