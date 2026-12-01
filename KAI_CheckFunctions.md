# KAI_CheckFunctions

This is a mixin class that contains loads of simple check functions that can check certain attributes of an actor, like if it can fly or is [[patrolling|https://zdoom.org/wiki/Monster_path]]. All of the functions contained in this mixin are [[clearscoped|https://zdoom.org/wiki/ZScript_variables#Scope_Modifiers]] unless otherwise specified. Allowing them to be used by [[data scoped|https://zdoom.org/wiki/Object_scopes_and_versions#Scoping_system]] classes like [[KAI_LOFRaycast]].

Also, unless otherwise specified, all these functions include exactly 1 parameter: _Other_, which is a pointer to the actor to check.

### CheckActorExists()
#### Parameters:
- ActorClass: A string to the actor class to check the existence of.
#### Function:
Returns true if there is an actor class that matches the string passed to _ActorClass_. If no such class exists (e.g it's part of a mod that is not currently loaded). It will return false.
### IsDead()
Returns true if the _Other_ actor is dead, false otherwise.
### IsIndestructible()
Returns true if the _Other_ actor is indestructible, false otherwise.
### HasBuddha()
#### Parameters:
- Other: The actor to check.
- NoPlayerCheck: If on, the function will not return true if the _Other_ actor is a player that has the buddha mode 1 or 2 cheats enabled.
#### Function:
Returns true if the _Other_ actor has one of the buddha flags or cheats on. Meaning that they can be harmed, but will never have their health reach 0.
### HasGodmode()
#### Parameters:
- Other: The actor to check.
- NoPlayerCheck: If on, the check just flat out returns false.
#### Function:
Returns true if the _Other_ actor is a player, and has one of the god mode 1 or 2 cheats on. This does nothing for unkillable NPCs, so use [[IsIndestructible()|https://github.com/inkoalawetrust/KAI/wiki/KAI_CheckFunctions#isindestructible]] for those instead.
### IsInanimateObject()
Returns true if the _Other_ actor is an inanimate object instead of a player or NPC. Returns false otherwise.
### IsCollidable()
#### Parameters:
- Other: The actor to check.
- Caller: The actor to check the [[collision groups of|https://zdoom.org/wiki/Actor_properties#ThruBits]], this can be kept null if not needed
#### Function:
Returns true if the other actor can be collided. If a _Caller_ is also specified, the function will also check if they have [[+ALLOWTHRUBITS|https://zdoom.org/wiki/Actor_flags#ALLOWTHRUBITS]] on, and if they do, will also account for the thrubits property.
### IsPatrolling()
Returns true if the _Other_ actor is currently patrolling, false otherwise.
### IsFrightening()
Returns true if the _Other_ actor is a frightening actor or player. This is different from the [[threat assessment system|Threat assessment]], it just checks if the [[+FRIGHTENING|https://zdoom.org/wiki/Actor_flags#FRIGHTENING]] flag or cheat is on.
### IsFlying()
Returns true if the _Other_ actor is a flying actor or player, false otherwise.
### IsInState()
#### Parameters:
- Other: The actor to check.
- CheckFor: The state label to check if _Other_ is within. Default state label is _Spawn_.
#### Function:
Returns true if _Other_ is within the specified state sequence, false otherwise. This is basically a wrapper for using [[InStateSequence()|https://zdoom.org/wiki/InStateSequence]].
### CanBeTargeted()
#### Parameters:
- Caller: The other actor whose target to check.
- Other: The actor to check.
#### Function:
Returns true if the _Other_ actor can be targeted. If they have NOTARGET, but the _Caller_ is already targeting them, it will still return true unless they have [[+NEVERTARGET|https://zdoom.org/wiki/Actor_flags#NEVERTARGET]].
### CanTakeFallDamage()
#### Parameters:
- Other: The actor to check.
#### Function:
Returns true if _Other_ is personally (And based on the map and gameplay settings) capable of taking fall damage, and not on a sector set to negate it.
### IsFast()
Returns true if _Other_ is [[fast|https://zdoom.org/wiki/Fast_monsters]], false otherwise.
### IsNecromancer()
Returns true if _Other_ is a necromancer-type enemy that resurrects corpses. Like vanilla Doom's [[Archvile|https://doomwiki.org/wiki/Arch-vile]].
### IsTeleportingMonster()
Returns true if _Other_ is a monster that mainly moves by teleporting from one point to the other, instead of actually moving with momentum, like players do. This is all monsters by default, however, monsters not based on [[KAI_Actor]] can be marked as moving with real momentum using [[KAI_DataToken|KAI_DataToken#velocitymonster]], KAI NPCs are marked with the [[+MOVESWITHVELOCITY|KAI_Actor#moveswithvelocity]] flag. Used by the [[Target prediction]] code to determine how to estimate the targets' trajectory.
#### Explanation:
[[TryMove|https://zdoom.org/wiki/TryMove]], which is the function that functions like A_Chase(), A_Wander(), and [[KAI_MoveTowards()]] call to move. Works by teleporting the monster from point A to B, as opposed applying actual momentum to move it there. This is unlike players (And monsters marked as such as specified above), who move how you would actually expect, by applying thrust in their direction of movement, and moving there from tick to tick. This is also why GZDoom has an option for interpolating the movement of monsters.
### IsTargetingAllies()
#### Parameters:
- Caller: This is the actor that the function checks if one of their allies is being attacked.
- Other: The actor to check if it is attacking one of the _Callers_' allies.
#### Function:
Returns true if _Other_ is targeting an ally of _Caller_, otherwise returns false. For friendly monsters, it only checks if the _Others_' target is also friendly. For hostile monsters, it checks if _Other_ is targeting them. If _Caller_ is a vehicle/turret then it checks if _Other_ is targeting its' hull or turret. If the _Caller_ has [[+NOINFIGHTSPECIES|https://zdoom.org/wiki/Actor_flags#NOINFIGHTSPECIES]], it will consider actors of the same species as _Caller_ being targeted by _Other_ to be allies.
### CheckHitboxIntersection()
#### Parameters:
- A: The first actor to check.
- B: The second actor to check.
#### Function:
[[Checks if the hitbox of A is intersecting with the hitbox of B.|https://developer.mozilla.org/en-US/docs/Games/Techniques/3D_collision_detection#aabb_vs._aabb]]
### GetHitboxBoundaries()
#### Parameters:
- Mo: The actor to get the hitbox boundaries of.
#### Function:
Gets the minimum and maximum boundaries of an actors' hitbox, and returns them as 2 vector3s.
#### Return:
- A vector3 with the minimum XYZ coordinates of the hitbox.
- A vector3 with the maximum XYZ coordinates of the hitbox.
### KAI_GetSpriteAngle()
#### Parameters:
- Other: The actor to get the sprite angle to.
- ViewAngle: The angle at which _Other_ is being looked at from.
- TicFrac: What tick fraction to use when account for actors with [[+INTERPOLATEANGLES|https://zdoom.org/wiki/Actor_flags#INTERPOLATEANGLES]]. Doesn't do anything.
#### Function:
Calculates the _ViewAngle_ that _Other_ is being seen from. This function is a copy of the native [[GetSpriteAngle()|https://github.com/ZDoom/gzdoom/blob/62f37079a7834b813f251818d1db6c80e644d209/src/playsim/actor.h#L1422]] function. However, it lacks the handling of actors with _+INTERPOLATEANGLES_, because of interpolation data that is not exposed to GZDoom.
The current tick fraction can be retrieved using [[System.GetTimeFrac()|https://zdoom.org/wiki/Structs:System]], however the fraction should always be 1.0, since it's being called from the playsim, which only runs exactly every tick. Unlike other segments of the engine like the renderer (Which the native version of this function is used from) and the UI scope.
#### Return:
- The angle that _Other_ is being viewed from.
### GetSwimmable3DFloor()
#### Parameters:
- Other: The actor to check.
#### Function:
Checks if the actor is within a swimmable 3D floor, and if they are, returns a pointer to it.
#### Return:
A pointer to the swimmable 3D floor _Other_ is in, if any.
### Get3DFloorFromModel()
#### Parameters:
- Model: The model/control sector of some 3D floor.
- Where: The sector to check the 3D floors of to find if any of them have _Model_ as their control sector.
#### Function:
Finds a 3D floor at _Where_ by seeing if its' control sector is the same as _Model_. This function was made to make sense of the native Blocking3DFloor, which in spite of the name, returns the CONTROL SECTOR of the 3D floor that blocked the actor, instead of the 3D floor itself.
#### Return:
A pointer to the actual 3D floor. If the _Model_ is not actually the model of ANY 3D floor at _Where_, it just returns null.
### IsInside3DFloor()
#### Parameters:
- Where: The position where we're checking for a 3D floor.
- Height: The height of the check. If checking for an actor instead of point in space, this would make the check return positive if the actors' height is within the boundaries of a 3D floor.
- IgnoreSwimmable: Treat being within non-solid 3D floors as not being inside of it. If we only care for blocking ones.
#### Function:
Returns the first 3D floor that the function finds that the specified position (And optionally height) are within.
### IsHarmfulSector()
> [!TIP]
> Without _Whom_, the function just checks if the specified sector is a crusher, since it has no other context to work with. Like if it's checking for monster hurtfloors.
#### Parameters:
- Sec: The sector to check.
- Whom: The specific actor we're checking if the sector is harmful to. Default is null.
- Check3D: Should the function check for 3D floors? Default is true.
#### Function:
Returns if and how the specified sector is harmful, either generically, or to a specified player or monster. The function has the following named enum returns (and hence generic sector hazards it detects):
- IHS_SAFE: No danger. This equals 0, so you can just use the function like a boolean return if you don't care about what way the sector is dangerous.
- IHS_HURTFLOOR: The sector is standard sector hurtfloor.
- IHS_HURTFLOORAIR: The sector is a hurtfloor with SECMF_HARMINAIR, meaning it hurts to be within the sector, period.
- IHS_CEILCRUSH: The sector contains a ceiling crusher.
- IHS_FLOORCRUSH: The sector contains a floor crusher.
- IHS_IN3DFLOOR: _Whom_ is within a harmful 3D floor, be it a swimmable 3D hurtfloor or a non-solid 3D volume.
- IHS_MONSTERSLAYER: The sector is set to instantly kill NPCs. Obviously this is only relevant if _Whom_ is an NPC. 
- IHS_ON3DFLOOR: _Whom_ is sitting on top of a 3D floor hurtfloor, like a 3D platform whose control sector is set to hurt players and/or NPCs.
### IsRoughDamageType()
> [!IMPORTANT]
> For an exhaustive list of each damage type every list includes, check the function source code in OtherCode.zsc, since the type lists can be subject to change.
#### Parameters:
- Dmg: The damage type that needs checking.
- RoughType: What list of damage types to compare against, the following lists are available:
  - DAM_EXPLOSIONS: Explosion damage types.
  - DAM_HOT: "Hot" damage sources, like fire and napalm.
  - DAM_MELEES: Melee damage sources, like punches and crashes and knifes.
  - DAM_ENERGY: "Energy" attacks, like electricity, lasers and plasma.
  - DAM_BALLISTIC: Ballistic weapons like railguns, generic bullets and shrapnel.
  - DAM_SCIFI: General futuristic weapons like rail/coilguns, particles beams and BFGs.
  - DAM_MEDIEVALMELEE: Pre-gunpowder melee weapons like spears, swords, and some of their assorted damage methods.
  - DAM_MEDIEVALRANGE: Pre-gunpowder weapons like bows and slings.
  - DAM_MAGIC: Magic-specific damage, like morph, life draining, or a literal "Magic" damage type.
  - DAM_COLD: "Cold" damage like freezing and frostbite.
  - DAM_TOXIC: Poisonous damage like, well, poison, acid, radiation, etc.
  - DAM_ENVIRONMENT: Environmental damage like the "exit" damage type, falling, quakes, wind, etc.
  - DAM_SPECIAL: Special damage types like InstantDeath and Massacre (i.e that one is used by the kill all/baddies commands) damage.
#### Function:
Returns true if _Dmg_ matches the damage type in the list it was checked against. So for example, if "ExplosiveImpact" is in the DAM_EXPLOSIONS list, it will return true.