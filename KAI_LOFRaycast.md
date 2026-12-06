# KAI_LOFRaycast
Parent class: [[LineTracer|https://zdoom.org/wiki/Classes:LineTracer]]

Child classes:
* [[KAI_BasicSightCheck]]
* [[KAI_LOFActorFinder]]
* [[KAI_LOFProjectileCheck]]
* [[KAI_HitChanceTracer]]

## Description
_KAI_LOFRaycast_ is the base LineTracer class for making custom line of fire/sight checks. Its purpose is to allow for easily making custom checks, such as a check for a unique attack an actor might have. Custom casts can be made and used by non [[KAI_Actor]] NPCs as well, of course.

## Features
- A foundation for making custom line tracers more easily, instead of having to start from scratch with LineTracer.
- Includes the [[KAI_CheckFunctions]] mixin, allowing custom raycasts to use all the actor checks the mixin includes.
- Contains functions of its' own for checks on any actors or level geometry the trace hits.

## Variables
#### BadLOF
**Type:** Boolean

This variable is used to return if the line of fire check successfully reached its' destination or not. If it's true, then the check failed, if false, then it succeeded.
#### Shooter
**Type:** Actor pointer

Stores a pointer to the actor that shot the raycast (Usually the actor doing the LOF check), useful for raycasts that need to do comparison tests between the shooter and an actor the trace hit, like checking if an actor that was hit is an enemy of the shooter.
#### Other
**Type:** Actor pointer

The actor that trace is looking for, if any, in the case of line of fire checks this is usually the __Shooter_'s target.
#### Mobjs
**Type:** [[Dynamic array|https://zdoom.org/wiki/Dynamic_arrays]]

Used to store pointers to each actor that was hit by the trace, if such info is needed. This doesn't work automatically, so you need to do it manually with [[AddToMobjList()|https://github.com/inkoalawetrust/KAI/wiki/KAI_LOFRaycast#addtomobjlist]]. It might also be good to null the HitActor variable of the [[TraceResults|https://zdoom.org/wiki/Classes:LineTracer#Fields]] field, particularly for ripper checks. And instead use this array, where the last actor in it will be the value of Results.HitActor.

## Functions
Note: Tracers also have access to all the [[KAI_CheckFunctions]] functions by default.

### VisualizeTracePath()
Note: This function is [[static|https://zdoom.org/wiki/ZScript_variables#Static]], so it can be called from everywhere.
#### Parameters:
- OriginPos: The Vector3 coordinate from which the line starts.
- FinalPos: The Vector3 coordinate at which the line ends.
- Distance: The distance for the line to cover, in map units.
- Spacing: How far apart each particle is, default is 4 map units.
- Params: The optional [[FSpawnParticleParams|https://zdoom.org/wiki/SpawnParticle_(ZScript)#FSpawnParticleParams]] struct to pass to the particles spawned.
#### Return type(s):
- None
#### Function:
A debug function which draws a line of white particles from _OriginPos_ to _FinalPos_. Useful for seeing what direction traces are going, what stopped them, etc.
### AddToMobjList()
#### Parameters:
- Other: The actor to add to the [[Mobjs|https://github.com/inkoalawetrust/KAI/wiki/KAI_LOFRaycast#mobjs]] array.
#### Return type(s):
- None
#### Function:
Adds _Other_ to the _Mobjs_ array, so that the code that create the trace can then access the array once the trace finishes, and see what actors it hit.
### CanShootAtProp()
#### Parameters:
- Other: The prop to check.
- HealthThreshold: The amount of health the props needs to be at or below for the check to return true.
#### Return type(s):
- Returns true if the prop is weak enough for the prop that the trace hit to not count as an obstacle, false otherwise.
#### Function:
Checks if the _Other_ actor is a [[destructible|KAI_CheckFunctions#isindestructible]] [[prop|KAI_CheckFunctions#isinanimateobject]], and its' health is at or below _HealthThreshold_. This can be useful to make an actor whose LOF check prevents it from shooting at actors it can't fire through, but still allows it to fire through them if the actor is weak enough to be destroyed quickly. [[The basic projectile LOF check|KAI_LOFProjectileCheck]] makes use of it for that purpose.
### IsSolidCorpse()
#### Parameters:
- Other: The actor to check.
#### Return type(s):
- Returns true if _Other_ is dead, but still collidable.
#### Function:
Checks if the _Other_ actor is a dead prop, NPC, or player. But their corpse can still be collided. This is useful for making LOF checks still return true for blocking non-props that are in the way. Such as the wrecks of dead [[vehicles|KAI_BaseVehicle]]. [[KAI_LOFProjectileCheck]] uses this as well.
### CantRipActor()
#### Parameters:
- Other: The actor to check.
- RipLevel: The rip level to check for.
- NoBossRip: Does the projectile the check is for have [[+NOBOSSRIP|https://zdoom.org/wiki/Actor_flags#NOBOSSRIP]] ? If yes, return true if _Other_ is a [[+BOSS|https://zdoom.org/wiki/Actor_flags#BOSS]].
#### Return type(s):
- Returns true if the specified _RipLevel_ CAN'T rip _Other_, and false if it CAN rip.
#### Function:
Checks if the specified [[rip level|https://zdoom.org/wiki/Actor_properties#RipperLevel]] this check is practically necessary if you are making a line of fire check for a [[ripper projectile|https://zdoom.org/wiki/Actor_flags#RIPPER]] attack. As it allows the check to return false of an actor that the projectile won't be able to rip through is standing in the way.
### BlockingLineInTheWay()
#### Parameters:
- Blocking: The [[linedef|https://zdoom.org/wiki/Structs:Line]] to check for.
- Flags: The flags to use for the check.
   - BLITW_HitscansToo: Check for hitscan blocking lines as well.
   - BLITW_HitscansOnly: ONLY check for hitscan blocking lines, useful if you are doing LOF checks for hitscan attacks, obviously.
#### Return type(s):
- Returns true if _Blocking_ would stop the attack the raycast is doing a LOF check for. False if it wouldn't.
#### Function:
Checks if the _Blocking_ line would stop the attack the raycast is being used for, remember, this function assumes a projectile attack by default. So use one of the _Flags_ if you want to make a LOF check for a hitscan attack.
### HitLevelGeometry()
NOTE: There is a bug where this function does not work well with [[single plane 3D floors|https://zdoom.org/wiki/Structs:F3DFloor#Flags:~:text=lower%20sidedef%20instead.-,FF_THINFLOOR,-%2D%20This%203D%20floor]], this is a problem with GZDoom, and I don't know how to fix it.

#### Parameters:
- Result: The [[TraceResults|https://zdoom.org/wiki/Classes:LineTracer#Fields]] struct of the line tracer. Needed to check all hit data to see if in the [[current callback|https://zdoom.org/wiki/TraceCallback]], the trace hit any actor and hitscan blocking level geometry.
- NotProjectile: The check is not needed for a projectile. So it doesn't treat 3D midtexes as passable even if they are set to let projectiles through. Used for example for the collision in [[KVT_Base]].
#### Return type(s):
- Returns true if the trace hit level geometry, false otherwise.
#### Function:
Checks if the trace hit any level geometry whatsoever, this function is useful for nearly all raycasts, unless you have an attack that goes through level geometry.
### IsHostile()
#### Parameters:
- Caller: The actor to check if _Other_ is an enemy of.
- Other: The actor to check if they are an enemy of _Caller_.
#### Return type(s):
- Returns true if _Other_ is hostile to _Caller_. False otherwise.
#### Function:
Checks if two actors are enemies of each other, if the _Caller_ is a KAI NPC it calls their [[IsActorHostile()|Virtual-functions#isactorhostile]] virtual. If it's not a descendant of [[KAI_Actor]] it calls [[IsHostile()|https://zdoom.org/wiki/IsHostile]] instead. Normally this will be a check between the [[Shooter|https://github.com/inkoalawetrust/KAI/wiki/KAI_LOFRaycast#shooter]] and the actor the trace hit. Useful for behaviors like making enemies of the shooter not count as obstacles for an attack, or making LOF checks for attacks that can't do friendly fire.
### CheckSightTo()
#### Parameters:
- Origin: The actor to do the sight check from.
- Other: The actor to check if _Origin_ can see.
- Range: The range of the sight check.
- NoBlockSight: Ignore sight blocking lines, false by default.
#### Return type(s):
- Returns true if _Origin_ can see _Other_ within the specified _Range_, false otherwise.
#### Function:
Checks if _Origin_ can see _Other_. This exists because the LineTracer class KAI_LOFRaycast is based on is [[data scoped|https://zdoom.org/wiki/Object_scopes_and_versions#Scoping_system]], and for some reason GZDooms' object scope considers [[CheckSight()|https://zdoom.org/wiki/CheckSight_(ZScript)]] to modify actors, instead of being purely an informational function.

#### See also
- [[Custom line of fire checks]]
- [[KAI_TurretCheckLOF()|Turret functions#kai_turretchecklof]]