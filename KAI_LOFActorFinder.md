# KAI_LOFActorFinder
Parent class: [[KAI_LOFRaycast]]

## Description
A raycast that picks up every actor it goes through and stores it in the [[Mobjs|KAI_LOFRaycast#mobjs]] array. Used by [[KAI_FindInLOF()|Turret-functions#kai_findinlof]].

## Variables
#### ActorLimit
**Type:** Integer

How many actors the trace should pick up before ending.

#### BlockMode
**Type:** Integer

The flags to pass to [[BlockingLineInTheWay()|KAI_LOFRaycast#blockinglineintheway]].