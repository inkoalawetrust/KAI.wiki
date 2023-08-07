# KAI_LOFProjectileCheck
Parent class: [[KAI_LOFRaycast]]

### Note
The class is actually called _KAI_ProjectileLOFCheck_, I misnamed while initially writing the wiki, so use _KAI_ProjectileLOFCheck_ instead ! However there is also a renamed version of this tracer with the wrong name in case you use it (BY ACCIDENT !).

## Description
This raycast is the basic projectile LOF check used by the KAI library. It should cover most use cases involving projectile attacks. Unlike the vanilla LOF checks, this one will also return false if an actor that would block the projectile is in the way. It also includes a few extra features, covered in the variables section below.

This tracer is used by [[KAI_TurretCheckLOF()|Turret-functions#kai_turretchecklof]].

## Variables
#### PropHealthThreshold
**Type:** Integer

If the tracer hits an actor that would otherwise block the attack the trace is for. But that actor is a prop that can be destroyed, and its' health is below this value. Then the trace will skip the actor instead of returning [[BadLOF|KAI_LOFRaycast#badlof]]. Has a default value of 400 HP.
#### SplashRadius
**Type:** Double

If the tracer misses the _Other_ actor, but the location of the missed hit is closer to the _Other_'s location that this value. Then the trace will stop, but not return [[BadLOF|KAI_LOFRaycast#badlof]]. This allows for an NPC to miss an explosive attack, but still fire it anyway if their target would be caught by the blast regardless. This will only do something if _Other_ doesn't have [[+NORADIUSDMG|https://zdoom.org/wiki/Actor_flags#NORADIUSDMG]].
#### FriendlyFire
**Type:** Boolean

The attack that this LOF check is for can harm and collide with NPCs and players friendly to the [[Shooter|KAI_LOFRaycast#shooter]].
#### ProjInfo
Stores a [[LOFProjInfo]] pointer, that is used to get additional info about the projectile the check is for without adding new variables and parameters to the tracer.

## Functions
### CanRipActor()
#### Parameters
- Who: The actor to check if they can be ripped.
#### Return type(s):
- Returns true if _Who_ can be ripped. Doesn't run if the tracer has an empty _ProjInfo_ pointer.
#### Function:
Checks if _Who_ can be ripped like [[CantRipActor()|KAI_LOFRaycast#cantripactor]] does. But also decrements the _RipDepth_ variable in _ProjInfo_ if _RipOnce_ is true (Meaning the projectile that the check is for has the flag on) for every rippable actor passed through, allowing the trace to behave like KAI rippers, and by extension properly account for the more complex behavior they have compared to normal projectiles.
### CaughtInTheBlast()
#### Return type(s):
- Returns true if _Other_ was caught in the [[SplashRadius|https://github.com/inkoalawetrust/KAI/wiki/KAI_LOFProjectileCheck#splashradius]]. False otherwise.
#### Function:
Checks if the distance between the current hit location of the trace and _Other_'s position are closer than the [[SplashRadius|https://github.com/inkoalawetrust/KAI/wiki/KAI_LOFProjectileCheck#splashradius]], the _Other_ actor isn't immune to blast damage, and the [[Shooter|KAI_LOFRaycast#shooter]] can see the _Other_ actor.