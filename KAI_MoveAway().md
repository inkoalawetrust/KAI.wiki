## KAI_MoveAway (Actor _Other_[, Int _Attempts_ = 32, Double _RunRad_ = 128, Int MaxSteps = 32, Double _DetourFactor_ = 1.0, Double _AngleLimit_ = 10, Int ChaseFlags = 0, Int Flags = 0])
#### Parameters:
- Other: The actor to run away from.
- Attempts: How many positions to try per next position picked. Default is 32.
- RunRad: The radius around which to find a viable position to run away to. Default is 128 map units.
- MaxSteps: How many steps the actor is allowed to take before having to find a new position to move away to. Default is 32.
- DetourFactor, AngleLimit, ChaseFlags, Flags: These parameters work the same as in [[KAI_MoveTowards()|https://github.com/inkoalawetrust/KAI/wiki/KAI_MoveTowards%28%29#parameters]]
- KMAFlags: Passes flags exclusive to this function like
   - KMA_STRAIGHT: The NPC will move away from _Other_ in a straight line instead of [[picking a random position furthest away|FindRandomMovePos()]] from _Other_.
   - KMA_USECORNERS: In addition to moving away from _Other_, the NPC will also try and run behind corners where _Other_ has no line of sight to the NPC.
- TargPos: If this vector isn't empty, it will be used in place of running away from _Other_, useful for making the actor run away from a position instead of an actor. Like for running away from [[hazards|Hazard-system]]. NaN by default. Requires _Other_ to be null as well to work properly.
#### Return type(s):
- None
#### Function:
Makes the NPC run away from the _Other_ actor, similar to how A_Chase()/NewChaseDir() makes the NPC move away from their target if [[the target is scary|https://zdoom.org/wiki/Actor_flags#FRIGHTENING]] or [[they are scared|https://zdoom.org/wiki/Actor_flags#FRIGHTENED]]. Except this is a separate function, and more sophisticated too. Picking positions away from _Other_ to actually move to, instead of just inverting the movement direction.
Actors reach the position they are supposed to run away to once they are within [[MeleeRange|https://zdoom.org/wiki/Actor_properties#MeleeRange]] of it, similar to ZDoom patrol points.

#### See also
- [[Smooth AI movement]]
- [[KAI_MoveTowards()]]
- [[KAI_Wander()]]
- [[Hazard-system]]