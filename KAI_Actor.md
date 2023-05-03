# KAI_Actor

## Class layout (Interactive):
Note: Right click on the linked nodes to use them.
```mermaid
flowchart TD
    A[KAI_Actor]
    click A "https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor"
    A --> B[KAI_Creature]
    click B "https://github.com/inkoalawetrust/KAI/wiki/KAI_Creature"
    B --> C[KAI_Humanoid]
    click C "https://github.com/inkoalawetrust/KAI/wiki/KAI_Humanoid"
    A --> D[KAI_BaseVehicle]
    click D "https://github.com/inkoalawetrust/KAI/wiki/KAI_BaseVehicle"
    D --> F[KAI_BaseProp]
    D --> E[KAI_BaseTurret]
    click E "https://github.com/inkoalawetrust/KAI/wiki/KAI_BaseTurret"
    E --> H[KAI_BaseTurretProp]
```
## Description
_KAI_Actor_ is the base NPC class of the KAI library. It's the class from which all other NPC types inherit from. And only holds behavior that would be applicable for all kinds of NPCs.

## Flags
These are the flags shared by all KAI NPCs.
#### NoTargetPrediction
The NPC will never use [[target prediction]] to lead its' shots ahead of its' target. Even if it uses [[the code required for that|https://github.com/inkoalawetrust/KAI/wiki/Misc-and-utility-functions/_edit#handletargetprediction]].
## Properties
These are the properties shared by all KAI NPCs.
#### AggressionMultiplier
How much more aggressive the NPC is, used by KAI_CheckMissileRange (TODO: Add link). The lower it is the more aggressive the NPC is. Basically a multiplier version of [[MinMissileChance|https://zdoom.org/wiki/Actor_properties#MinMissileChance]], [[+MISSILEMORE|https://zdoom.org/wiki/Actor_flags#MISSILEMORE]], and [[+MISSILEEVENMORE|https://zdoom.org/wiki/Actor_flags#MISSILEMORE]]
#### ThreatLevel
The NPCs' threat level, used by the [[threat assessment]] system to determine how dangerous an NPC is. Non-KAI actors can also get a threat level using the [[KAI_DataToken]] item.
#### ThreatLevelThreshold
Specifies a threshold for a [[threat level|https://github.com/inkoalawetrust/KAI/wiki/AssessThreatLevel()#threat-levels]], you can use this property to make your NPC perform a special action if another actors' threat level is at or above this level. Like using different attacks. Used by [[KAI_LandVehicleChase()]] to make vehicles drive away from NPCs at or above this threshold.