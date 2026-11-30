All NPCs in the library share a set of common [[virtual functions|https://zdoom.org/wiki/ZScript_virtual_functions]]. Which allow them to define custom behaviors on a per-class basis. Like for defining custom attack decision code without having to create your own chase function from scratch.

### UserVariableDefaults()
#### Parameters:
- None
#### Return type(s):
- None
#### Function:
Used to set the actors' default [[user variable|https://zdoom.org/wiki/Using_user_variables_in_ZScript]] values, for variables that did not have a custom value passed to them in the editor. GZDoom already has a [[//$UserDefaultValue editor key|https://zdoom.org/wiki/Editor_keys]]. However only works for actors spawned by the map. While this function allows for values to also be set for actors spawned by ACS or the console.
#### Example:
Say your NPC has a User_SpecialAttackChance variable, allowing mappers to define how likely the actor is to do a special attack. The default chance should be 24 out of 255 for [[every time it attacks|https://github.com/inkoalawetrust/KAI/wiki/Virtual-functions#shouldattack]]. //$UserDefaultValue can set the default value for NPCs placed on the map. But the default value will be kept to 0 for NPCs spawned through ACS, or the console.
```php
	//$UserDefaultValue 24
	Int User_SpecialAttackChance; //How often does the NPC do its' AOE attack ?
```
This is where UserVariableDefaults() helps:
```php
	Override Void UserVariableDefaults()
	{
		If (User_SpecialAttackChance == 0) User_SpecialAttackChance = 24; //Default AOE chance.
	}
```
### CanAttack()
#### Parameters:
- None
#### Return type(s):
- True or false.
#### Function:
Returns whether or not the NPC can currently attack, by default it just checks if the actor has a missile or melee state, is not dead, and is not in [[a SECF_NOATTACK sector|https://zdoom.org/wiki/Structs:Sector#:~:text=uint-,Flags,-%2D%20Contains%20flags%20related]]. More or less vanilla behavior.
### ShouldAttack()
#### Parameters:
- NoStateJump: If true, the actor should not jump to any state even if the function returns true. This needs to manually be obeyed by overrides to this virtual.
#### Return type(s):
- Returns true if the actor should attack, and also makes them actually enter the intended attack state if _NoStateJump_ is off.
#### Function:
This virtual is the attack decision code of KAI NPCs. By default, it is to be used by [[chase functions]] to determine what attack the NPC should perform, if any, and make them actually go to that state. Overriding it allows for custom attack decision code on a per-actor basis, without needing to write new chase functions or other hacks.
#### Default behavior:
By default, this virtual is a mostly direct ZScript rip of [[A_Chase's attack decision code|https://sourcegraph.com/github.com/ZDoom/gzdoom/-/blob/src/playsim/p_enemy.cpp?L2568-2602]]. So naturally, it behaves the same as well.
### OnWander()
#### Parameters:
- None
#### Return type(s):
- Returns true or false, if it returns false, the rest of KAI_Wander() is not called, preventing the NPC from wandering.
#### Function:
Allows executing code every time [[KAI_Wander()|https://github.com/inkoalawetrust/KAI/wiki/Movement-functions#kai_wander]] is called, or aborting the functions' execution.
### GetAttackLocation()
#### Parameters:
- None
#### Return type(s):
- Returns a Vector3 coordinate to the location at which the NPC is going to attack.
#### Function:
Used to determine where the NPC is going to attack at.
#### Default behavior:
If the NPC has a target, it returns their position, otherwise it returns a null vector*.
### IsActorHostile()
> [!NOTE]
> This is a [ClearScope](https://zdoom.org/wiki/ZScript_variables#Scope_Modifiers) function. So that it can be called from [[KAI_LOFRaycast]] as well.
#### Parameters:
- Other: The actor to check if it is hostile.
#### Return type(s):
- Returns true if _Other_ is hostile, false otherwise
#### Function:
Checks if the _Other_ actor is an enemy to the calling KAI NPC or not. Can be used to give NPCs different conditions for if another actor is an enemy or not. Like for making an enemy NPC that doesn't always consider other NPCs to not be hostile like [[IsHostile()|https://zdoom.org/wiki/IsHostile]] does.
#### Default behavior:
Just calls IsHostile() by default.
### HandleNPCGroupEvent()
#### Parameters:
- EventType: The event type that affected the group the NPC is in. To get the group event enums, either do KAI_NPCGroup.GRPEVNT_WHATEVER or WhatGroup.GRPEVNT_WHATEVER.
- Affected: The actor that was affected by the event that struck the group, such as the actor that joined or left the group.
- WhatGroup: What specific group that the NPC is in was affected by this event ?
#### Function:
Called when an NPC group that the NPC is in is struck by an event, as long as the group doesn't have the NPCGRP_NOMEMBERALERT flag. Useful for making individual NPCs react to events on their own, like getting mad if a specific group member dies, or saying something when a new member joins.
#### Default behavior:
Does nothing if the event type is GRPEVNT_NONE, the _Affected_ pointer is null, or the NPC itself is dead. These checks should usually be added as quick checks when you override this function.
```
		If (EventType == KAI_NPCGroup.GRPEVNT_NONE || !Affected || IsDead(Self))
			Return;
```
### AssessThreatLevel()
#### Parameters:
- Other: The actor whose threat level should be assessed.
- CheckPlayers: Should players be returned as THREAT_UNSTOPPABLE if they have buddha or god mode. Or be automatically returned as THREAT_DANGEROUS otherwise ? Default is true.
#### Return type(s):
- Returns a threat level as an enum value.
#### Function:
Determines how dangerous the _Other_ actor is. For more information, check the [[AssessThreatLevel()]] article.
### HandleFollowingActor()
#### Parameters:
- BasePos: With the default code, this is the fallback position vector to return if no position or actor to follow is found. On its' own, it could be used for whatever else per-actor, such as being a position to offset from.
- IgnoreDontFollowPlayers: Used to make the actor ignore +DONTFOLLOWPLAYERS if that flag is relevant in the code.
#### Return type(s):
- A Vector3 that is the position of where the NPC should follow, in case it isn't necessarily following an actor pointer. But if an actor IS returned, this vector should be that actors' position!
- A pointer to the actor the function has determined should be followed.
#### Function:
As the name says, handles determining what actor or position the NPC should follow around.

By default it makes the actor follow nothing if the current order isn't ORDER_FOLLOW.
Otherwise if the actor is hostile, [[it makes them follow the leader of the first group they're in|AI-functions#getfirstplayernpcgroup]], or fall back to following their master pointer (If any). If the actor is friendly, it will try to follow the player through the first group they're in, and if they're not in any player-led groups, follow their friendplayer. If IgnoringPlayers is on, it will follow a similar group follow logic as for hostile NPCs, check for a non-player master to follow if there's no groups its' in, and then finally fall back to the friendplayer if there's nobody else to follow.
### OnOrderChange()
#### Parameters:
- NewOrder: The new order that SetNPCOrder() will give to the NPC.
- All other parameters are the same as in the SetNPCOrder() call that triggered the virtual.
#### Return type(s):
- If it returns true, SetNPCOrder() will run, otherwise, it will abort.
#### Function:
Can be used to pass additional logic to NPCs whenever they have an order given. Such as to react in a certain way if ordered by a commander of a specific class type, or do some special behavior if the function was called from ACS and such.
### AfterOrderChange()
#### Parameters:
- OldOrder: The previous order that the NPC had before SetNPCOrder() changed it.
- All other parameters are the same as in the SetNPCOrder() call that triggered the virtual.
#### Function:
Works like OnOrderChange(), except that it is called after all of SetNPCOrder() is called.
### OnProjectileDeflect()
> [!WARNING]
> Due to GZDoom having half broken vector support, the deflection funnel dimensions are output as a function return instead of just being passed by reference. Altering _Funnel_ will NOT reflect outside the virtual!

> [!IMPORTANT]
> All parameters besides _Projectile_ are passed by reference, meaning that if you alter the parameter directly, the OnActorDeflect() parameters will directly change.
#### Parameters:
- Projectile: The projectile that is going to deflect
- FailChance: The chance of the deflection failing, this is the random chance OnActorDeflect() calculated for the deflection to fail. NOT the callers' DeflectionChance property. If it goes higher than the aforementioned property, the deflection will not occur.
- DamFac: The callers' DeflectDamageFactor. Can be altered to change how much damage the caller takes.
- VelFac: The callers' DeflectSlowDownFactor. Can be altered to change how much the projectile (de/a)ccelerates post-deflection.
- Funnel: The callers' DeflectionFunnel. Can be altered to change the size and shape of the funnel.
#### Return type(s):
- Returns the Vector4 funnel for OnActorDeflect() to use.
#### Function:
Called when A projectile detects it can deflect with the caller in [[OnActorDeflect()|KAI_BaseProjectile#onactordeflect]]. This function can be used to just detect when a projectile deflects from the caller, or can also be used to entirely alter the behavior of the deflection. For example, the deflection can be aborted entirely by setting the fail chance super high.
#### Examples
This is how my [[Military Vehicles Pack|https://github.com/inkoalawetrust/Military-Vehicles-Pack]] uses this virtual to add deflection effects on impact:
```
	//MVP projectile deflections add slight variation to the parameters. Alongside playing deflection sounds and sparks.
	Override Vector4 OnProjectileDeflect (Actor Projectile, Int &FailChance, Double &DamFac, Double &VelFac, Vector4 Funnel)
	{
		Vector4 Ret = Super.OnProjectileDeflect (Projectile, FailChance, DamFac, VelFac, Funnel);
		If (FailChance >= DeflectionChance) //Not happening.
			Return Ret;
		
		VelFac *= FRandom (0.8,1.0);
		DamFac *= FRandom (0.8,1.0);
		Ret.XY *= FRandom (0.8,1.2);
		Double VertRNG = FRandom (0.8,1.2);
		Ret.Z *= VertRNG; Ret.W = VertRNG;
		//MVP Specific effects.
		TextureID NullTex;
		For (Int I = 0; I < 24; I++)
		{
			Projectile.A_SpawnParticleEx (
			"yellow",
			NullTex,
			STYLE_Add,
			lifetime:23,
			size:3,
			xoff:FRandom (6,-6),
			yoff:FRandom (6,-6),
			zoff:FRandom (6,-6),
			velx:FRandom (1,-1),
			vely:FRandom (1,-1),
			velz:FRandom (1,3),
			accelz: FRandom (-0.1,-0.25)
			);
		}
		A_StartSound (Projectile.BounceSound,flags:CHANF_OVERLAP,1,0.9); //Ricochet sound, uses the BounceSound property, naturally.
		
		Return Ret;
	}
```

And this is how it can be used to directly alter deflection parameters based on custom conditions:
```
	Override Vector4 OnProjectileDeflect (Actor Projectile, Int &FailChance, Double &DamFac, Double &VelFac, Vector4 Funnel)
	{
		//This particular damage type makes the projectile more likely to not deflect, but if it does, the funnel  in which it can fly off in is much tighter.
		If (Projectile.DamageType == 'LargeRifleBullet')
		{
			FailChance += 104;
			Funnel.X = 10; Funnel.Y = -10;
			Funnel.Z = 10; Funnel.W = -10;
		}
		
		Return Super.OnProjectileDeflect (Projectile, FailChance, DamFac, VelFac, Funnel);
	}

```
### CustomFlyingMovement()
#### Parameters:
- TargetPos, DetourFactor, AngleLimit, ChaseFlags, Flags, PitchLimit: The virtual takes the same parameters as KAI_MoveTowards() so that the function passes them to it.
#### Return type(s):
- Return false to simply have the code run before the stock flight movement. Return true to completely override it.
#### Function
Allows for adding unto, or overriding the movement of the KMT_3D flag on [[KAI_MoveTowards()]]. Requires the [[CustomFlyer|KAI_Actor#CustomFlyer]] flag to be turned on for the actor for KAI_MoveTowards() to run the virtual. If the virtual returns false, the stock point-to-point flight runs after the virtual, if it returns true, only the code in the virtual runs and the original flight logic is ignored, for totally custom implementations.
### SayVoiceLine()
#### Parameters:
- Type: [[The type of voice line|Voice-system#default-voice-types]] the actor will say, default types are:
  - VOICE_NONE: No voice type uttered at all, can be useful if for example you want a custom voice type spoken, but if it can't be found, the actor just says nothing.
  - VOICE_SEE, VOICE_PLAYERSEE, VOICE_FEAR, VOICE_IDLE, VOICE_HAZARD, VOICE_PLAYERFEAR, VOICE_ORDERCHANGE, VOICE_GROUPJOIN, VOICE_GROUPLEAVE, VOICE_DEATH, VOICE_ALLYDEATH, VOICE_ALLYPLAYERDEATH, VOICE_ENEMYDEATH, VOICE_ALLYVEHICLEDEATH, VOICE_ENEMYVEHICLEDEATH, VOICE_ALLYREVIVE, VOICE_ENEMYREVIVE, VOICE_REVIVE: [[Check here for the voice types and their normal intended purpose.|Voice-system#default-voice-types]]
- Voice: A pointer to the [[KAI_Voice]] to use, generally the return of [[GetNPCVoice()|KAI_EventHandler#getnpcvoice]] (Or a cached result) is used here.
- CustomType: The name of the custom voice type to look for in the _Voice_ pack. Useful for, say, allowing NPCs to comment on more specific things, like a particular species of enemy they encounter.
- Volume: The volume at which the voice line is said, default is 1.0.
- Attenuation: The attenuation at which the voice line is said, default is ATTN_NORM.
- Channel: The sound channel for [[A_StartSound()|https://zdoom.org/wiki/A_StartSound]] to play the voice line at, default is CHAN_VOICE (Duh).
#### Return type(s):
- Returns true if the actor said a voice line, false if not.
#### Function:
Makes the NPC say a random voice line from the [[voice pack|KAI_VOICE]] and _Type_ (Or _CustomType_) passed.

If a _CustomType_ for SayVoiceLine() to look for is passed, but isn't found because the _Voice_ doesn't have it, the function will instead play the default _Type_ passed, this is useful as fallback voice line for the NPC to say.
#### Examples
An example of an NPC using one of the default voice types:

`SayVoiceLine(VOICE_IDLE,KAIHandler.GetNPCVoice(User_Voice),volume:0.35,0.85);`

An NPC saying a custom voice type:

`SayVoiceLine(VOICE_NONE,KAIHandler.GetNPCVoice(User_Voice),"Taunt",0.35,0.85);`

This NPC has a unique voice type for being spooked by demons, but also has VOICE_FEAR passed as the default type, so if the pack being searched for doesn't have a _FearDemon_ voice type, they will instead utter a generic fear line if available.

`SayVoiceLine(VOICE_FEAR,KAIHandler.GetNPCVoice(User_Voice),"FearDemon",0.45,0.85);`

*A vector with a value of (Double.NaN,Double.NaN,Double.NaN), or -2147483647 on each member. Which is returned as an empty Vector3 by [[IsEmptyVector3|https://github.com/inkoalawetrust/KAI/wiki/KAI_Math#isemptyvector3]].