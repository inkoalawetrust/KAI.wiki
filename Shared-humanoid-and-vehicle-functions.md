This is a list of all the functions (And variables) that are shared between both [[humanoid|KAI_Humanoid]] and [[vehicle|KAI_BaseVehicle]] NPCs.

### DetermineHitChance()
#### Parameters:
- Other: The actor to check if the caller can hit.
- Smart: If true, the check will be done by firing actual LOF traces at _Other_, instead of doing a simpler distance based calculation.
- Distance: The distance to _Other_ used by the Dumb algorithm for caching if desired, if this field is left unused, the function will calculate the distance itself.
- DumbSpread: The spread of the attack when using the Dumb algorithm, can only be a perfect cone.
- Shots: How many shots is the check firing ? Used by both Dumb and Smart algorithms, default is 1 shot.
- Offset: Offsets the origin of the Smart algorithms' tracers relative to the shooter.
- Spread: A Vector4 value that stores the horizontal and vertical spread of the Smart algorithms' tracers:
   X: Minimum horizontal spread
   Y: Maximum horizontal spread
   Z: Minimum vertical spread
   W: Maximum vertical spread
- Range: The maximum range of the hypothetical attack.
- TargZOfs: Offsets the vertical position that Smart algorithms' tracers are fired at relative to _Other_. Can be used to pass the value of a function like [[GetTurretAimOffset()|Turret-functions#getturretaimoffset]].
- Flags:
   - DHC_HOSTILES: Counts any other actors hit by the Smart check that [[are hostile to the caller|Virtual-functions#isactorhostile]] as successful hits too.
   - DHC_THRUHOSTILES: Implies DHC_HOSTILES, Smart check traces will go through any enemy actor already hit by another shot tracer.
#### Return type(s):
- The number of hypothetical hits that landed on _Other_.
#### Function:
Returns a number of hits that will potentially land on _Other_ from the caller. Allowing you to determine how many hits will land on an enemy. The number of hits can either be determined by actually [[firing traces from the caller to the shooter|KAI_HitChanceTracer]] or by doing a purely distance based check using math.
#### Example
This full auto zombieman fires 10 hitscans at his enemies, but will not shoot if less than 5 of them land on his enemy.
```php
	Override Bool ShouldAttack (Bool NoStateJump)
	{
		If (!Super.CanAttack() || !Super.ShouldAttack()) Return False;
		
		If (DetermineHitChance (Target, False, dumbspread:2, 10, range:MaxTargetRange) >= 5)
		{
			If (!NoStateJump)
				SetStateLabel (MissileState);
			
			Return True;
		}
		
		Return False;
	}
```
### KAI_HasCoverHere()
> [!IMPORTANT]
> This function (And KAI_FindNearbyCover()) ONLY handle finding potential cover from something. It's up to you to make your NPC actually do something with this information, like going behind said cover.
#### Parameters:
- Other: The actor to check if we can take cover from.
- InCoverAlready: Is the function being called while already in cover? If yes, it will fire longer traces than normal, to prevent the function from returning that there's no cover too easily.
- MinDist: If _Other_ is within this distance to the caller, the function automatically returns false. Default is 72, setting this to 0 turns it off.
- TraceDist: The distance of the traces to fire, X is the normal trace distance, Y is the distance to use if _InCoverAlready_ is true. Default is (48,128).
- Heights: The heights relative to the caller to fire the traces from, X is the eye level, and Y the hip level. Default is (50, 18).
- ActorCover: If the cover check finds an inanimate prop in the way. It must meet these conditions to count as cover. X is the minimum radius, Y is the minimum height, and Z is the minimum health. Default is (32, 40, 30). Setting all 3 to -1 turns off taking cover behind objects entirely.
- From: Only return that this is valid cover if _From_ has a line of sight to _Other_. Default is Null, which means no sight check is done.
#### Return type(s):
- Returns true if the actor can take cover here.
- Returns a non-NaN vector3 of the actual cover position if the check passes.
#### Function:
Checks if the caller can take cover from _Other_ at its' current position. This works by firing two traces at _Other_, one for the "eyes" of the caller and another for their "hip", if the eye check is unobstructed but the hip check is, then that the actor is covered at this location. This can be used to check if actors are in a position where they can hide from enemies while still being able to attack themselves.
### KAI_FindNearbyCover()
#### Parameters:
- SideDist: How far away to the left and right to check for cover.
- Spacing: How spaced apart within each _SideDist_ the checks are. i.e if the spacing is set to 8 and distance to 192, a check is done every 24 map units on each side.
- Other, InCoverAlready, TraceDist, Heights, ActorCover, From: All the arguments to pass to KAI_HasCoverHere().
#### Return type(s):
- Returns the closest position to the left or right that is covered from _Other_. If none is found it returns a NaN vector.
#### Function:
This function is basically a wrapper for KAI_HasCoverHere(), that checks to the left and right of the caller for cover, if cover to both the left and right is found, it will pick the closest of the two. And it also still checks for cover directly in front of the caller, which if it finds will not run the side checks. This is useful for if you want to locate cover not just in front of the caller, but also to their sides.