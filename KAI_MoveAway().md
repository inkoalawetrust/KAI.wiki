## KAI_MoveAway (Actor _Other_[, Int _Attempts_ = 32, Double _RunRad_ = 128, Int _MaxSteps_ = 32, Double _DetourFactor_ = 1.0, Double _AngleLimit_ = 10, Int _ChaseFlags_ = 0, Int _Flags_ = 0, Int _KMAFlags_ = 0, Vector3 _TargPos_ = (Double.NaN, Double.NaN, Double.NaN), KAIMoveParams ExtraParams = Null])
#### Parameters:
- Other: The actor to run away from.
- Attempts: How many positions to try per next position picked. Default is 32.
- RunRad: The radius around which to find a viable position to run away to. Default is 128 map units.
- MaxSteps: How many steps the actor is allowed to take before having to find a new position to move away to. Default is 32.
- DetourFactor, AngleLimit, ChaseFlags, Flags: These parameters work the same as in [[KAI_MoveTowards()|https://github.com/inkoalawetrust/KAI/wiki/KAI_MoveTowards%28%29#parameters]]
- KMAFlags: Passes flags exclusive to this function like
   - KMA_STRAIGHT: The NPC will move away from _Other_ in a straight line instead of [[picking a random position furthest away|FindRandomMovePos()]] from _Other_.
- TargPos: If this vector isn't empty, it will be used in place of running away from _Other_, useful for making the actor run away from a position instead of an actor. Like for running away from [[hazards|Hazard-system]]. NaN by default. Requires _Other_ to be null as well to work properly.
- Params: Passes parameters from the _KAIMoveParams_ struct for the actor to use. The parameters used by KAI_MoveAway() itself and what they do can be found [[here|KAIMoveParams#retreat-parameters]].
#### Return type(s):
- None
#### Function:
Makes the NPC run away from the _Other_ actor, similar to how A_Chase()/NewChaseDir() makes the NPC move away from their target if [[the target is scary|https://zdoom.org/wiki/Actor_flags#FRIGHTENING]] or [[they are scared|https://zdoom.org/wiki/Actor_flags#FRIGHTENED]]. Except this is a separate function, and more sophisticated too. Picking positions away from _Other_ to actually move to, instead of just inverting the movement direction.
Actors reach the position they are supposed to run away to once they are within [[MeleeRange|https://zdoom.org/wiki/Actor_properties#MeleeRange]] of it, similar to ZDoom patrol points. If [[KMT_3D|KAI_MoveTowards()#KMT_3D]] is passed as a flag, then this function will make the actor move away in 3D.

##### Running behind corners
The function can also allow for making NPCs that are retreating run away to the closest corner cover to their left or right, where the _Other_ or _TargPos_ they're running from has no direct line of sight nor can walk in a straight line to reach them. The max distance the function can check and how many substeps the check can be split to (To find the closest covered substep) can be controlled by passing the _CornerDist_ and _CornerDiv_ variables to a KAIMoveParams struct, respectively. This feature just works by using [[KAI_CheckCorners()|AI-functions#KAI_CheckCorners]].

###### KMT_3D
In 3D mode, KAI_MoveAway() will use [[KAI_CheckCorners3D()|AI-functions#KAI_CheckCorners3D]] instead. Which checks around the flying actor in a vertical clock-like pattern, but otherwise behaves similarly to the left and right checks of its' 2D counterpart. KAIMoveParams' _CornerDist_ and _CornerDiv_ do the same thing, but you also need to use _CornerSlices_, which determines how many slices the check projects around the actor, think of it like a vertical version of what the 2D obstacle avoidance does.

##### Obstacle avoidance
The function also allows NPCs to try avoiding obstacles in front of them, instead of bumping into them then trying to squirm around said obstacle. Which should in theory allow them to more elegantly avoid said obstacles than the stock KAI_MoveTowards() allows. The check runs from the left to right. The distance to check in front of the actor and how many slices around the actor to split the checks to (To make them move to the first unobstructed step) can be controlled by passing the _ObstacleDist_ and _ObstacleSlices_ variables to a KAIMoveParams struct, respectively. This feature just works by using [[KAI_AvoidObstacles()|AI functions#kai_avoidobstacles]].

###### KMT_3D
Obstacle avoidance for flyers works very differently. It instead fires a sphere of traces around the actor, and getting an average of the end spots for all of them, so if a bunch hit an obstacle and end prematurely, the average is skewed away from said obstacle. Then it shoves the flier towards that averaged position away from any obstacles, after each step away from whatever it's running from. The speed at which KAI_MoveAway() pushes the actor to the avoidance position every step can be set with _ObstacleSpeed_. This uses [[KAI_AvoidObstacles3D()|AI-functions#KAI_AvoidObstacles3D]]. Below is a list of what KAI_AvoidObstacles3D() parameter each relevant variable in KAIMoveParams maps to:

HorzTraces -> ObstacleSlices

VertTraces -> ObstacleDiv

Distance -> ObstacleDist

Threshold -> ObstacleThreshold

Magnitude -> ObstacleMagnitude

MinDist -> ObstacleMinDist

#### See also
- [[KAIMoveParams]]
- [[Smooth AI movement]]
- [[KAI_MoveTowards()]]
- [[KAI_Wander()]]
- [[Hazard system]]