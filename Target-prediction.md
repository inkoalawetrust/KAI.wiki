_NOTE: Target prediction is far from perfect, from my experience it seems to break down in scenarios like enemies with 1 tic long states (e.g a fast Pinky with massively inflated speed). As of 2/5/2023, I do not know how to fix these issues with it, but if you have a solution, feel free to PR it, or to contact me about it so that I can fix it._

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Target%20Prediction%20Small.png)

NPCs made using the KAI library have the ability to lead their shots when firing projectile attacks, allowing them to shoot at where their target will likely be at by the time the projectile arrives, instead of dumb firing at where their target was at the moment of shooting. This allows them to be a bit (Or a lot) better at attacking distant and/or fast targets, instead of always missing like normal monsters do.

**Target prediction enabled:**

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Target%20Prediction%20On.gif)

**Target prediction disabled:**

![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/No%20Target%20Prediction.gif)

## How it works
The way KAI target prediction differs from simply calling [[VelIntercept()|https://zdoom.org/wiki/VelIntercept]], VelIntercept() only works on actors that already have velocity, like players (Who move with it), or actors being flung by an explosion or earthquake. But monster movement works differently, instead of monsters actually propelling themselves, they simply take small teleport steps. The KAI's target prediction accounts for that too, meaning that it works both for players AND monsters. (Most of the time, see above)

The way it works is that the position that the NPCs' target had in the last tick is tracked every tick in [[KAI_Actor]]'s Tick() override. And then those coordinates are used by [[HandleTargetPrediction()|https://github.com/inkoalawetrust/KAI/wiki/Misc-and-utility-functions#handletargetprediction]]), which uses the last and current ticks' positions of the enemy monster, to give it a temporary fake velocity, call VelIntercept(), and then remove that temporary velocity.

#### See also:
- [[HandleTargetPrediction|https://github.com/inkoalawetrust/KAI/wiki/Misc-and-utility-functions/#handletargetprediction]]
- [[LastEnemyPosition & CurrentEnemyPosition|https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor#lastenemyposition-currentenemyposition]]