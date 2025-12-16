# KAI_BaseProjectile
Parent class: [[FastProjectile|https://zdoom.org/wiki/Classes:FastProjectile]]

## Description
This is the base class for projectiles made with the KAI library. You do not need to make projectiles based on this class, but does so does provide some benefits:
- It's based on FastProjectile, so it can properly move both with fast and slow projectiles.
- Unlike fast projectiles, gravity and bouncing/reflecting work on KAI projectiles just like they do on standard ones.
- It's got a custom trail system made for VERY fast projectiles, since the stock FastProjectile trails break down at speeds above ~120 MU/tic.
- It has a deflection function, which makes the projectile deflect like a bullet.
- Allows rippers to only rip each actor they hit once, and specify how many rips it can perform before losing its' ripper flag.
- Has code that allows you to change the visual pitch of the projectile based on its' actual pitch. Similar to what [[KAI_BaseTurret]] allows for.
- Has a virtual that is called for each trail spawned, with a pointer to the trail.
- Not really a feature, but KAI projectiles face the direction they are heading at immediately after spawning.

## Features
### Trail spawning
![The trail of a KAI projectile.](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Shell%20Trail.png)

_KAI_BaseProjectile_ has a custom trail spawning system, which spawns a line of trail Visual Thinkers once the projectile is fired, which then moves relative to it for every tick. Which allows for solid bullet tracer-like trails that work regardless of how fast the projectile is. Unlike FastProjectile trails, which begin breaking up with really fast projectiles like the same shell as in the above image.

![The trail of a really fast projectile using just the stock FastProjectile trails](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Fucked%20Shell%20Trail.png)
### Deflection
![A KAI vehicle deflecting a bullet projectile](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Deflected.png)

KAI projectiles have the ability to deflect off of actors. Especially useful for bullet deflection effects. This works differently from ZDooms normal projectile reflection. Deflection chances, angles, damage penalties etc can be specified on a per-actor basis by setting their [[deflection properties|KAI_Actor#deflection-properties]]. Non-KAI_Actor based classes can [[data tokens|KAI_DataToken#projectile-deflection-parameters]] with the parameters passed for the projectile to deflect from them.

Deflection is handled on [[OnActorDeflect()|https://github.com/inkoalawetrust/KAI/wiki/KAI_BaseProjectile]], with a [[OnProjectileDeflect()|Virtual-functions#onprojectiledeflect]] virtual for KAI_Actors about to deflect the projectile.

## Flags
#### NoTrailLine
Make the projectile use the stock FastProjectile trail spawning code instead of the new system.
#### NoFriendlyFire
The projectile will not collide with actors friendly to its' shooter.
#### RipOnce
Used for ripper projectiles, this flag makes them only rip through each actor they hit once, instead of ripping and applying damage multiple times, which makes handling ripper damage and LOF checks simpler. And also prevents inconsistent damage, like Revenants taking less damage than Arachnotrons due to being smaller.
#### Deflectable
Marks the projectile is being affected by actors with deflection properties. AKA it can be deflects. Useful for projectiles like bullets.

## Properties
#### TrailDelay
How many ticks should it take after the projectile spawns before it begins spawning a trail ? This affects both FastProjectile and KAI trails.
### Custom trail properties
These properties only matter for the custom trail spawning system.
#### TrailSprite
The VisualThinker to use for trail pieces, must be based on [[KAI_Tracer|KAI_BaseProjectile#kai_tracer]].
#### MaxTrails
The maximum length of the trail line.
#### InitialTrailsSkipped
How many trails pieces extending from the front of the projectile should not be spawned ? Useful for making trails not spawn inside of projectiles.
#### TrailFadeAndScaleStart
After which trail piece should the scale and/or alpha of the subsequent trail pieces begin falling off. Useful for making [[trails like this|https://cdn.discordapp.com/attachments/762804188807168010/1103456285820719275/image.png]].
#### ScaleAmountX, ScaleAmountY
How much should the X and Y scale, respectively. Begin increasing from each trail piece. Negative amounts lower the scale.
#### FadeAmount
How much should the alpha scale from each next piece. Positive amounts increase the alpha, negatives lower it.
#### TrailLineSpacing
How spaced apart should the trail pieces be, in map units.
#### RipDepth
How many rips the ripper projectile can perform before stopping.
#### Iterations
KAI projectiles build on FastProjectiles, which means that after every tick, the projectiles' movement is broken down into sub-steps to better handle collision at high speeds. This property controls how many substeps are usesd, lower values can potentially help performance, especially if the projectile isn't travelling that fast (How many substeps a projectile will need for its' speed is up to you to decide). Default is 8 substeps.

BUG: This flag might cause issues with tightly spaced actors, like ripping a lot more actors or doing additional damage. I've tried a few solutions but they either didn't work or made things worse.

## Variables
#### DontCollide
The actor to ignore collision with, this is primarily set by DoDeflection() to prevent projectiles getting stuck inside actors.
#### LastRipped, PreLastRipped
Stores the last actor that was ripped by a ripper, and the actor before it that was ripped. Used by the +RIPONCE flag to stop rippers from ripping the actor they already hit. And handled by StoreLastRipped().
#### LastTracerPosition, CurrentTracerPosition
Tracks' the projectiles' tracer pointer like [[LastEnemyPosition does for NPCs|KAI_Actor#lastenemyposition-currentenemyposition]].

## Functions
### TrailSpawn()
#### Parameters
- Trail: A pointer to the _KAI_Tracer_ trail segment spawned.
#### Function
Called for every trail segment spawned by the projectile when it is initially created. Only used by the KAI's custom trail line spawning code.
### ActorTrailSpawn()
#### Parameters
- Trail: A pointer to the _KAI_TracerActor_ trail segment spawned.
#### Function
Behaves like _TrailSpawn()_ but for spawning more expensive actor-based trails instead, also used by trails spawned with the stock FastProjectile trail code. And of course can also be used for any custom projectile trail code you might wanna make (Just like TrailSpawn() can).
### OnActorDeflect()
#### Parameters
- Deflectee: The actor which the projectile hit and might deflect off of.
#### Function
Called when a projectile collides with _Deflectee_. Handles the projectile deflection logic:
- Aborting if the projectile isn't flagged as bDeflectable, or if the _Deflectee_ hit cannot have deflection parameters the projectile must obey (Isn't a KAI_Actor AND doesn't have a KAI_DataToken).
- Getting the deflection parameters from the KAI_Actor, or if it's not a KAI_Actor but has a KAI_DataToken, the token.
- Calling the [[OnProjectileDeflect()|Virtual-functions#onprojectiledeflect]] callback if _Deflectee_ is a KAI_Actor. This callback can override the exact parameters of the deflection, such as aborting it, and generally giving the _Deflectee_ more granular control over deflection, such as for making an actor that deflects certain deflectable projectiles more easily.
- Abort if the _Deflectee_'s deflection chance is lower than the random chance of the deflection not occuring.
- Call DoDeflection() (See below).

### DoDeflection()
#### Parameters:
- FromWhat: The actor that the projectile is deflecting off of.
- DamFac: How much is the damage the _Victim_ receives by the deflected projectile reduced, relative to its' normal damage ?
- VelFac: How much is the projectile slowed down or sped up post deflection ? Default is 1 (No change).
- Funnel: The range in which the projectile can bounce away from the _Victim_. This is a vector4, where XY and why are the min and max horizontal bounds, and ZW the vertical bounds.

#### Function:
Deflects the projectile off the _FromWhat_ actor. This function is be used in the projectiles' [[OnActorDeflect()|]]. But is also useful for stuff like more custom deflection logic, such as making a projectile deflect from specific types of actors like indestructible ones.
### KAI_SeekerMissile()
#### Parameters:
- Threshold: If the projectile is within this FOV of the tracer, it will instantly face the target.
- Strength: How much of the angle to the tracer the projectile will use, this can range from 0.0 to 1.0, 1.0 means that it instantly faces the tracer.
- Flags: The flags to pass to the function, supports all the A_SeekerMissile flags except for SMF_PRECISE.
   - SMF_SMART: Instead of moving to where the tracer currently is, the projectile will go to where they will be in the next tick.
- Inaccuracy: How inaccurate should the projectile be in each axis, when tracking the tracer ? This works like actor radii, so a value of (8,8,8) will make the track position a random point within a 16x16x16 MU cube.
- Distance, Chance: Works like the A_SeekerMissile() parameters, and only does something if SMF_LOOK is on.
#### Return type(s):
- Returns true if the projectile successfully tracked the tracer, like A_SeekerMissile() does.
#### Function:
Makes the projectile move towards its' tracer pointer, if any. This is a ZScript version of [[A_SeekerMissile()|https://zdoom.org/wiki/A_SeekerMissile]], with full 3D tracking by default. It does work differently however.
### GetFutureTrajectory()
#### Parameters:
- Inaccuracy: The Vector3 passed by KAI_SeekerMissile to randomize the tracking pos with every call.
#### Return type(s):
- A Vector3 of where the tracer will be in the next tick.
#### Function:
Tracks where the projectiles' tracer will be in the next tick.
### UpdateProjectileElevation()
#### Parameters:
- FaceDown: The sprite frame to return if the projectiles' pitch is within 30 to 70 degrees.
- FaceDown2: The sprite frame to return if the projectiles' pitch is over 70 degrees.
- FaceStraight: The sprite frame to return if the projectiles' pitch is within 30 to -30 degrees.
- FaceUp: The sprite frame to return if the projectiles' pitch is within -30 to -70 degrees.
- FaceUp2: The sprite frame to return if the projectiles' pitch is below -70 degrees.
- Mirror: If the actor is facing down, mirror the FaceDown and FaceDown2 frames vertically with [[+YFLIP|https://zdoom.org/wiki/Actor_flags#YFLIP]]. Can be used to save up on sprite elevations, similar to mirror sprites horizontally.
#### Return type(s):
- Returns a sprite frame number based on the conditions above.
#### Function:
This function returns a [[sprite frame|https://zdoom.org/wiki/Structs:State#:~:text=uint8-,Frame,-%2D%20The%20frame%20id]] based on the pitch. Used to make projectiles able to visually face up and down like [[vehicle turrets|KAI_BaseTurret]]. Preferably this should be called every few ticks.
#### Example
This is how the function is used by one of the projectiles in my Military Vehicles Pack mod. The missiles' first animation frame is C (Facing straight head like normal), and the state that loops until the projectile impacts has [[a malleable sprite frame|https://zdoom.org/wiki/Sprite#Special_names]], which makes it easier for me to call _UpdateProjectileElevation()_ to change the sprite sheets' frame based on the projectiles' pitch. The frame letters corresponding to each number are also mapped in the code comment.
```php
		Spawn:
			MVP1 C 0;
			MVP1 # 4 Light ("AutocannonTracer")
			{
				A_FaceMovementDirection ();
				Frame = UpdateProjectileElevation (5,6,2,3,4); //F, G, C, D, E
			}
			Wait;
```
### GetAngleToPos()
[[Direct copy of the eponymous function from KAI_Actor, due to KAI_BaseProjectile not inheriting from it.|Misc-and-utility-functions#getangletopos]]
### IsHostileToShooter()
#### Parameters:
- Other: The actor to check if they are hostile to the projectiles' shooter (Stored in the target pointer).
#### Return type(s):
- Returns true if _Other_ is hostile to the projectiles' shooter, false otherwise.
#### Function:
Checks if the _Other_ actor is an enemy of the projectiles' target. If the projectiles' target is a [[KAI_Actor]], then the [[IsActorHostile()|Virtual-functions#isactorhostile]] virtual of the target is called. If they are not a KAI actor, the native [[IsHostile()|https://zdoom.org/wiki/IsHostile]] is called instead.
### StoreLastRipped()
#### Parameters:
- Victim: The actor to store in the LastRipped pointer.
#### Function:
If the projectile is a ripper, this stores the actor that was hit, and the actor that was ripped before that.
### IncrementRipDepth()
#### Parameters:
- Victim: The victim of the rip. Does nothing.
- FromOverride: Set this to true if the function was called from an override to SpecialMissileHit(). If you have custom conditions for what the ripper can't rip.
#### Function:
Decrements the _RipDepth_ property every time the projectile successfully rips through an actor. And remove the ripper flag once it the depth equals 1 or less.

NOTE:
If your ripper projectile has additional conditions that make it ignore an actor that KAI_BaseProjectiles' SpecialMissileHit() considered a successful collision. You can undo the new rip information by storing _LastRipped_ and _PreLastRipped_ in pointers before calling Super.SpecialMissileHit(), and then reverting the pointers post-super callback. If the additional conditions failed, something like this:
```php
	Override Int SpecialMissileHit (Actor Victim)
	{
		Actor OldLastRip = LastRipped; Actor OldPreLastRip = PreLastRipped;
		
		Int Result = Super.SpecialMissileHit(Victim);
		
		If (Result == -1 && fail_conditions)
		{
			LastRipped = OldLastRip; PreLastRip = OldPreLastRip; //Revert pointer changes in the super callback.
			RipDepth++; //Undo depth counter countdown.
			Result = 1;
		}
		
		Return Result;
	}
```
## KAI_Tracer
_KAI_Tracer_ is a [[VisualThinker|https://zdoom.org/wiki/Classes:VisualThinker]], and is the object class accepted by KAI_BaseProjectile.TrailSprite. Due to being a visual thinker, it runs about twice as fast as _KAI_TracerActor_ does, running more or less the same code. It has the following variables and functions for controlling its' behavior:

### Variables
Note: Most of these are really just relevant for trail segments spawned by the projectile trail line code, hence why these are mostly things that are otherwise directly settable with [[VisualThinker.Spawn()|https://zdoom.org/wiki/Classes:VisualThinker#Static]].
#### DefaultScale
An FVector2 variable. Used to specify the default scale that the thinker uses. Should ideally be set in _SetProperties()_. The virtual sets this to (0.5,0.5) by default
#### DefaultSprite
A TextureID variable. Used to set the graphic that's attached to the thinker. Should also be set in _SetProperties()_.

#### NoWarp
Boolean flag. Makes the trail segment not warp relative to its' _Owner_ using the specified _WarpOffsets_.
#### DestroyIfNoOwner
Boolean flag. Makes the thinker remove itself if it has no _Owner_, or the _Owner_ is a projectile that has detonated.

#### RanPostBeginPlayEarly
Internal boolean. Just used by the trail line spawning code to run PostBeginPlay() early (Like BeginPlay() in actors, which thinkers don't have in general). To ensure the right order of execution for setting rendering properties like the thinkers' visual scale. The flag is there to ensure PostBeginPlay() doesn't run twice at a later date, when the engine actually calls it.
#### WarpOffsets
Vector3 variable. Keeps track of where to warp the trail segment relative to the _Owner_ pointers' position.
#### SpawnedWhen
Keeps track of the time the thinker spawned for GetAge(). Like the SpawnTime variable in actors.
#### Owner
A pointer to the actor the trail segment is attached to.

####
### Functions
#### SetProperties()
This is the virtual function used by _KAI_Tracer_ to set defaults like what graphic to use, what scale, etc for the thinker. Called by PostBeginPlay(), and should also be called first in PostBeginPlay(), before any of the code that might use the variables it sets the default values of.
#### GetAge()
Functions identically to the actor function. Might be useful if if you need something that requires the trails' age, like making it despawn after sometime.

## KAI_TracerActor
_KAI_TracerActor_ is a trail actor class. Not used on its' own in favor of _KAI_Tracer_. This actor runs almost no code in its' Tick() virtual, it's purely a visual effect. It does however use existing actor flags and properties to control its' behavior:
- ReactionTime: How long the tracer should exist before being removed, measured in tics.
- bNeverRespawn: Turning on this flag causes the trail to automatically vanish if it has no master or its' master is dead.
- bStandStill: The trail will not warp relative to its' target.

#### See also:
- [[Target prediction]]
- [[HandleTargetPrediction|https://github.com/inkoalawetrust/KAI/wiki/Misc-and-utility-functions/#handletargetprediction]]