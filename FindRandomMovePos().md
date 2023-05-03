## FindRandomMovePos ([Vector3 _RelativeTo_ = [[Null|https://github.com/inkoalawetrust/KAI/wiki/KAI_Math#isemptyvector3]], Int _Attempts_ = 32, Double _CheckRad_ = 128, Int _Filter_ = FRMP_FURTHEST])
#### Parameters:
- RelativeTo: The position that the _Filter_ should measure distance relative to. If left as (Double.NaN, Double.NaN, Double.NaN), then only the FRMP_RANDOM filter will work.
- Attempts: How many random positions should be generated around the callers' _CheckRad_. Default is 32.
- CheckRad: The radius around which random positions will be picked. Default is 128 map units.
- Filter: What is the criteria for the random position to return ? Criteria include:
   - FRMP_FURTHEST: Return the random position that is the furthest from _RelativeTo_. This is the default filter.
   - FRMP_CLOSEST: Return the random position that is the closest to _RelativeTo_.
   - FRMP_RANDOM: Return a totally random position. As long as the caller can actually go to it.
#### Return type(s):
- Returns a Vector3 that matches the criteria of the _Filter_.
#### Function:
Generates a number of random positions around the caller, filtering out the invalid ones. Then the final position out of the valid ones to be returned is determined by the _Filter_ parameter. It's used by [[KAI_Wander()]] and [[KAI_MoveAway()]] to find positions for NPCs to move to after the current ones have been reached. Therefore this function is mostly useful if you want to make a custom movement function.
#### Example:
This is how KAI_MoveAway() uses the function. It picks a random position that is the furthest from the actor the NPC needs to run from. And runs there.
```php
	Void KAI_MoveAway (Actor Other, Int Attempts = 32, Double RunRad = 128, Int MaxSteps = 32, Double DetourFactor = 1.0, Double AngleLimit = 10, Int ChaseFlags = 0, Int Flags = 0)
	{
		If (!Other) Return;
		
		//Got a goal to head to, no time to get spooked.
		If (Flags & KMT_CHASEGOAL && Goal && bChaseGoal)
		{
			KAI_MoveTowards (Goal.Pos, DetourFactor, AngleLimit, ChaseFlags, Flags);
			Return;
		}
		
		//If there's already a prior position to move to, begin moving there instead. Until within melee range of that position.
		If (!KAI_Math.IsEmptyVector3 (NextMovePos) && NewPosStepCount <= MaxSteps && Level.Vec3Diff (Pos,NextMovePos).Length() >= MeleeRange)
		{
			KAI_MoveTowards (NextMovePos, DetourFactor, AngleLimit, ChaseFlags, Flags);
			NewPosStepCount++;
			Return;
		}
		//Once the position is reached, empty the the NextMovePos vector;
		Else
		{
			NextMovePos = (Double.NaN,Double.NaN,Double.NaN);
			NewPosStepCount = 0;
		}
		
		NextMovePos = FindRandomMovePos (Other.Pos,Attempts,RunRad,FRMP_FURTHEST); //Pick whichever position is the furthest from Other.
	}
```

#### See also
- [[AI functions]]
- [[KAI_MoveAway()]]
- [[KAI_Wander()]]