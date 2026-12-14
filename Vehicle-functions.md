> [!NOTE]
> For a list of functions shared by both vehicles and [[humanoids|KAI_Humanoid]], [[look here|Shared-humanoid-and-vehicle-functions]]!

These are the ZScript functions shared by all vehicles and turrets.

### SpawnTurret()
#### Parameters:
- TurretClass: The class of the turret to spawn, must be based on [[KAI_BaseTurret]]
#### Return type(s):
- None, for a pointer to the spawned turret, just check the _[[Turret|KAI_BaseVehicle#Turret]]_ pointer.
#### Function:
This function handles the basic tasks for spawning a vehicle turret, like setting its' allegiance, passing the vehicles [[spawn flags|https://zdoom.org/wiki/HandleSpawnFlags]] to the turret, etc. Useful if you have custom turret spawning logic in [[SpawnVehicleTurret()|KAI_BaseVehicle#spawnvehicleturret]], such as a vehicle that can have different turrets through [[a user variable|https://zdoom.org/wiki/Using_user_variables_in_ZScript]].
### KAI_VehiclePushActors()
#### Note:
This function must be called before the actor moves, but after the position to move to has been decided, to push any obstacles out of the way. Refer to how it's used in [[KAI_MoveTowards()]] as an example.
#### Bug:
Depending on how many pushable obstacles are stacked next to each other, this function may cause game freezes in spite of the recursion failsafe !
#### Parameters:
- Source: The actor who is pushing the obstacles away, this is normally the vehicle itself.
- MovePos: The XY position to check for pushable obstacles to push away at.
- MaxPushRadius: The maximum radius a blocking obstacle can have before the vehicle can no longer push it, normally this value is the vehicles' [[MaxPushRadius|KAI_BaseVehicle#maxpushradius-maxpushheight]].
- MaxPushHeight: Ditto
- Blockers: A pointer to an actor array can be passed to this parameter, to have pointers to all the actors that blocked the vehicle at _MovePos_, even if the vehicle can't necessarily push them.
- Depth: The recursion depth of the function, basically, how many times the function has called itself (Depth+1), if it goes above 32, it terminates. THIS IS NOT MEANT TO BE USED ! It's only used to make vehicles able to push multiple obstacles stacked next to each other.
#### Function:
Pushes all pushable obstacles that are intersecting the the callers' hitbox at _NextPos_ away. This must be called before the vehicle actually moves.
The function can also push multiple obstacles that are stacked and collide with each other, like a bunch of traffic cones set up like bowling pins. However, the behavior is incredibly finicky due to Doom's broken physics, so it's generally recommended to just not get pushable obstacles stacked next to each other like that.

If it's monsters, they will be allowed to clip through objects, since they can walk out of objects they are clipping into. This makes it feasible to push crowds of enemies around.
### KAI_VehicleCrushObstacles()
#### Parameters:
- Victims: An array list of all the actors to apply Crush damage to.
- Damage: How much crush damage to do to the _Victims_. Normally the vehicles' [[VehicleCrushDamage variable|KAI_BaseVehicle#crushdamage]] is passed here.
#### Function:
Performs crushing (The exact "Crush" damage type used by actual sector crushers) damage to the actors contained in the _Victims_ array. This function is used in conjunction with the _Blockers_ parameter of KAI_VehiclePushActors() to optionally crush the actors that blocked it's next move, even if it couldn't push them. [[If an actor in the Victims array is too large to crush|KAI_BaseVehicle#maxcrushradius-maxcrushheight]], it will be ignored. Does nothing if [[bNoCrushing|KAI_BaseVehicle#nocrushing]] is true.
### KAI_VehicleRetreat()
#### Parameters:
- Other: The actor to retreat from.
- Distance: How far back to pick a position away from the _Other_ actor.
- CheckDistance: How far ahead of the vehicle to check for obstacles, so the vehicle can try to avoid them. A value of 0 disables obstacle avoidance.
- Slices: How many angles around the caller to check for obstacles (360 degrees / slices). A value of 0 here also disables obstacles avoidance.
- Flags:
   - VRF_ZIGZAG: Instead of driving in a straight line away from _Other_. The reverse angle will randomly vary every few steps, to move in a more zig-zag pattern.
- DetourFactor, AngleLimit, ChaseFlags, Flags: These parameters work the same as in [[KAI_MoveTowards()]].
#### Return type(s):
- Not a return, but this does set the NPCs' [[NextMovePos|KAI_Actor#nextmovepos]].
#### Function:
Makes the vehicle retreat from _Other_, unlike [[KAI_MoveAway()]], this function picks the furthest _Distance_ away from the other actor, [[instead of a random spot that is the furthest|FindRandomMovePos()]]. Even more unlike KAI_MoveAway(), this function will attempt to make the vehicle avoid hitting any obstacles that are _CheckDistance_ ahead of the vehicle.
### KAI_LandVehicleChase()
[[See here.|KAI_LandVehicleChase()]]
### HandleChaseTimer()
#### Return type(s):
- None
#### Function:
Handles the vehicles' [[SearchTime|KAI_BaseVehicle#searchtime]] property. Used by [[KAI_LandVehicleChase()]] and can also be called independently on turrets if you want them to be able to stop chasing their target and switch to a new one.
### FollowPlayerControl()
#### Parameters:
- MaxDist: The distance to check if the vehicles' friendplayer is within. Default is 384 map units.
#### Return type(s):
- None
#### Function:
Checks if the player the vehicle is following is within _MaxDist_, if they are then the function turns [[+DONTFOLLOWPLAYERS|https://zdoom.org/wiki/Actor_flags#DONTFOLLOWPLAYERS]] on, otherwise it turns it off. This is used by [[KAI_LandVehicleChase()]] to try and prevent friendly vehicles from dogpiling the player and blocking their way.
### RetargetVehicleHull()
[[See here|AI functions#RetargetVehicleHull]]
### KAI_CrushCorpses()
#### Parameters:
- RadiusMultiplier: The amount to multiply the crushing radius of the vehicle by. Default is 1.0, which only crushes corpses the vehicle is touching.
#### Function:
Handles [[crushing|https://zdoom.org/wiki/ZScript_virtual_functions#:~:text=bool-,Grind,-(bool%20items)]] any non-flying corpses the vehicle is touching. Useful for making vehicles that can crush corpses they drive or walk over. Like tanks. Must be called every time the vehicle moves ideally, to crush the corpses after every move. Does nothing if [[bNoCrushing|KAI_BaseVehicle#nocrushing]] is true.
## See also
- [[KAI_BaseVehicle]]
- [[Turret functions]]