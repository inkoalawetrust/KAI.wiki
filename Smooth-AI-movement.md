One of the biggest differences you'll notice between normal Doom monsters and monsters made using the KAI library is the movement.
Movement in vanilla Doom and ZDoom is done by making the monster move in one of 8 cardinal directions, which is mostly fine for Dooms' monsters, but still a bit odd. But when it comes to the movement of larger NPCs, like large creatures or vehicles, the stock Doom movement is particularly egregious, with results like making huge monsters take near instant 180 degree turns.

https://user-images.githubusercontent.com/56005600/236092009-b3eb07c5-6d9b-467b-9f89-4aa26c0cbb6a.mp4

But the KAI library handles movement differently, instead of 8 cardinal directions, KAI monsters are free to walk around in whichever angle they want, allowing them to move more organically, in addition, the amount by which they can turn around is limited by default, which makes the movement even more logical and "realistic", no more giant monsters taking abrupt 180 degree turns !

https://user-images.githubusercontent.com/56005600/236094115-65c30429-e1a9-4840-bc33-3521499bb4c7.mp4

KAI NPCs have more thought and purpose behind their movement than vanilla monsters even when it comes to wandering around aimlessly !

https://user-images.githubusercontent.com/56005600/236096857-2e0f770e-303c-444e-a88f-db7c90d774d1.mp4

# Flying
Unlike vanilla movement, which is done through taking small teleportation steps, KAI NPCs fly by actually propelling themselves from point A to B. Allowing them to move as smoothly as possible and also accelerate and decelerate. KAI's flying movement is also entirely different from vanilla while retaining features like scaling obstacles, but implementing better, such as flying KAI NPCs being able to scale down a 3D floor standing in the way, because going down is the quicker way to overcome the 3D floor. Flying movement can also be added upon or entirely replaced by your own point-to-point flying logic.

TBD: Add clip of a full flying NPC.

The movement of KAI monsters is primarily handled through [[KAI_MoveTowards()]] and a handful of movement functions that can be found here:
## [[Movement functions]]