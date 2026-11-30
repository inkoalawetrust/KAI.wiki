## KAI_Wander ([Int _Attempts_ = 24, Double _RunRad_ = 256, Int MaxSteps = 72, Double _DetourFactor_ = 0.5, Double _AngleLimit_ = 10, Int ChaseFlags = 0, Int Flags = 0])
#### Parameters:
- Attempts: How many positions to try per next position picked. Default is 24.
- RunRad: The radius around which to find a viable position to go to. Default is 256 map units.
- MaxSteps: How many steps the actor is allowed to take before having to find a new position to move to. Default is 72.
- DetourFactor, AngleLimit, ChaseFlags, Flags: These parameters work the same as in [[KAI_MoveTowards()|https://github.com/inkoalawetrust/KAI/wiki/KAI_MoveTowards%28%29#parameters]]. However the _DetourFactor_ is halved.
#### Return type(s):
- None
#### Function:
Makes the NPC pick random positions around _RunRad_ for them to head to, wandering aimlessly looking for a fight. Basically a more sophisticated and organic acting [[A_Wander|https://zdoom.org/wiki/A_Wander]].

Actors reach the position they are supposed to go to once they are within [[MeleeRange|https://zdoom.org/wiki/Actor_properties#MeleeRange]] of it, similar to ZDoom patrol points.

Like A_Wander() it also handles making friendly monsters follow players instead of wandering, unless +DONTFOLLOWPLAYERS is on.

Additional code can be ran before KAI_Wander() using the [[OnWander()|Virtual-functions#OnWander]] virtual.
#### Example
This stupid Pinky just pointlessly wanders around.
```php
Class WanderingPinky : KAI_Actor Replaces Demon
{
	Default
	{
		Health 150;
		PainChance 180;
		Speed 10;
		Radius 30;
		Height 56;
		Mass 400;
		Monster;
		+FLOORCLIP
		SeeSound "demon/sight";
		AttackSound "demon/melee";
		PainSound "demon/pain";
		DeathSound "demon/death";
		ActiveSound "demon/active";
		Obituary "$OB_DEMONHIT";
		Tag "$FN_DEMON";
	}
	
	States
	{
		Spawn:
			SARG AABBCCDD 2 Fast KAI_Wander();
			Loop;
		}
}
```

#### See also
- [[Smooth AI movement]]
- [[KAI_MoveTowards()]]
- [[KAI_MoveAway()]]