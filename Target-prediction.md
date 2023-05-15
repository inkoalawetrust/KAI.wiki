_NOTE: Target prediction isn't perfect, currently its' primary issue is that there is no way to automatically determine if the target only moves with momentum (Like players), trust me, I tried for like 2-3 days and only ended up with rage at how arcane and broken Doom physics are. So you must mark your momentum-only actors with the [[VelocityMonster|KAI_DataToken#velocitymonster]] variable if they aren't based on [[KAI_Actor]]. I will add a way to mark KAI monsters in the future, or rather make them ONLY move with momentum by default._

NPCs made using the KAI library have the ability to lead their shots when firing projectile attacks, allowing them to shoot at where their target will likely be at by the time the projectile arrives, instead of dumb firing at where their target was at the moment of shooting. This allows them to be a lot better at attacking distant and/or fast targets, instead of always missing like normal monsters do. They have two methods to do this which this page overviews.

## Explanation
Let's start off simple(-ish), the primary reason that target prediction is required and is noteworthy is that by default monsters do not actually move. While players move by actually applying momentum to themselves like you'd expect, monsters move by calling [[TryMove|https://zdoom.org/wiki/TryMove]], which moves them from point A to B by actually teleporting them a set amount of map units away, the distance of which is what the ubiquitous [[speed property|https://zdoom.org/wiki/Actor_properties#Speed]] is for. GZDoom has rendering interpolation applied to these teleport steps, to smooth out the movement of monsters, which is why it's not normally noticeable.

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Vanilla%20monster%20movement.gif)

As you can see, when the interpolation is turned off, it becomes obvious that monsters actually move by teleporting.

This requires the KAI library to need some really specialized handling to be able to actually make NPCs fire at teleporting monsters, which is how the majority of all Doom monsters (Including other modded ones) move. Hence why it's so noteworthy.

# [[VelInterceptEx()|Misc and utility functions#velinterceptex]]
This is the simplest way to perform target prediction on your NPCs, and is shared by all KAI NPCs. _VelInterceptEx()_, like the name implies, is a more advanced version of the native [[VelIntercept()|https://zdoom.org/wiki/VelIntercept]] function. Unlike _VelIntercept()_, this function can also account for the movement of normal monsters like explained above. Including being able to account for monsters that are calling TryMove() while also being thrust, such as when a monster is hit by an explosion but still trying to move towards its' target. _VelInterceptEx()_ should pretty much always be used in place of _VelIntercept()_ if you want your non-vehicle NPCs to fire ahead of their targets' trajectory. It also includes a field of view check, that is used to prevent oddities like monsters firing right behind them.

# Vehicle target prediction
![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Target%20Prediction%20Small.png)

[[Vehicle turrets|KAI_BaseVehicle]] have the most advanced version of the library's target prediction. Instead of having to just call _VelInterceptEx()_ on the projectile your vehicle fires. _The turret itself_ will instead move ahead of their targets' trajectory based on where the target will be [[by the time the turrets' attack arrives|KAI_BaseTurret#attackspeed-fastattackspeed]]. Similar to how real world weapons like anti-air guns and CIWS systems work. No VelIntercept() hacks needed. Like the simpler _VelInterceptEx()_ method, this also works with monsters experiencing knockback.

**Target prediction enabled:**

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Target%20Prediction%20On.gif)

_Yellow line: Where the turret is currently aiming. White line: Where the turret wants to aim._

As you can see, the turret is moving ahead of the Pinky it's tracking, while also still being able to keep track of it after each shell knocks it back. As evidenced by the yellow line bouncing with every impact of the shells.
**Target prediction disabled:**

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/No%20Target%20Prediction.gif)

#### See also:
- [[VelInterceptEx()|https://github.com/inkoalawetrust/KAI/wiki/Misc-and-utility-functions/#velinterceptex]]
- [[AimAtTarget|Turret functions#aimattarget]]
- [[AttackSpeed & FastAttackSpeed|KAI_BaseTurret#attackspeed-fastattackspeed]]
- [[LastEnemyPosition & CurrentEnemyPosition|https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor#lastenemyposition-currentenemyposition]]