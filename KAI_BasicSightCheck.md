# KAI_BasicSightCheck
Parent class: [[KAI_LOFRaycast]]

## Description
This class is a raycast alternative to [[CheckSight()|https://zdoom.org/wiki/CheckSight_(ZScript)]] due to the [[scope system|https://zdoom.org/wiki/Object_scopes_and_versions#Scoping_system]] not allowing the function to be called from within a [[KAI_LOFRaycast]] tracer. It's used by [[CheckSightTo()|KAI_LOFRaycast#checksightto]].

## Variables
#### GoodLOS
**Type:** Boolean

Returns true if [[SightTarget|https://github.com/inkoalawetrust/KAI/wiki/KAI_BasicSightCheck#sighttarget]] is in sight of [[Shooter|KAI_LOFRaycast#shooter]]. False otherwise.
#### SightTarget
**Type:** Actor pointer

The actor that the [[Shooter|KAI_LOFRaycast#shooter]] is looking for.
#### NoBlockSight
**Type:** Boolean

Set to true if the sight trace should ignore sight blocking lines. False otherwise.
