> [!CAUTION]
> The library is still WIP !

> [!IMPORTANT]
> As a rule of thumb and unless otherwise stated, the library is basically a bag of individual code pieces and features that don't do much on their own, and which sometimes try to make as few assumptions as possible about how they'll be used, it's up to you (Using the ZScript/coding knowledge you already have) to make use for them how you want. Some examples:
> - The [[Order system]] basically does nothing on its' own, you decide how and when you want your monster to act based on its' current order, how it reacts when receiving them.
> - While there's some basic built-in chase functions you are somewhat expected, and it'd be ideal if, you write your own custom chase loops, or if you want you could also still just use A_Chase() or some custom function that makes use of nothing from KAI.

Welcome to the KAI wiki, the wikis' purpose is to document the KAI (Koala AI) Library and its' usage, serving as a code reference for classes, methods, and variables. It may not be a full substitute for having to look at the libraries' codebase, but it should at least reduce the need to do so.

Aside from code reference. The wiki also contains a few guides on tasks like setting up the library, and using it to make custom NPCs with it. (TBD)


_**NOTE: It is assumed that you have at least a decent understanding of ZScript and/or UZDoom. If you do not, then it is suggested that you read [Agent Ash's ZScript guide](https://jekyllgrim.github.io/ZScript_Basics/) first, before trying to use the KAI or any other ZScript library.**_

## Using the library in your projects
For info on how to use the library in your own mods/maps, [[read this page|Mod-interoperability]].

## My Discord server
For help, suggestions, etc. My Discord server can be found here: https://discord.gg/SxU9Cem3ef

# Classes
The NPC base classes. For a (Mostly) full list of KAI classes, check the sidebar. The whole concept of NPC types and their layout is vaguely modelled after [[VJ Base|https://github.com/DrVrej/VJ-Base]].
* [[KAI_Actor]]
   - [[KAI_Creature]]
      - [[KAI_Humanoid]]
   - [[KAI_BaseVehicle]]
      - [[KAI_BaseTurret]]

# CVARs
The library includes the following server-side CVARs.
#### KAI_DebugPrintMessages
Allows debugging console messages to actually be printed if on, off by default. Due to ZScript not allowing for passing varargs between functions, there is no generic debug print function. So you must manually check if this CVAR is on before each debug message printed like this:

`If (KAI_DebugPrintMessages) Console.Printf ("aeiou");`
#### KAI_DebugTurretAim
Makes [[vehicle turrets|KAI_BaseTurret]] produce 2 particle trace lines every time they call [[AimAtTarget|Turret-functions#aimattarget]]. A white line, that is aimed at the direction the turret wants to traverse to. And a yellow one, aimed at the direction the turret is actually aiming at.
#### KAI_DebugHitChance
Makes [[DetermineHitChance()|Shared-humanoid-and-vehicle-functions#determinehitchance]] print debug information on the values by its' Basic and Smart algorithms, such as what actor called the function. For the latter, it also prints out the start and end position of each trace. Along with showing successful traces in green, and failed ones in red.
#### KAI_DebugPrintGroupEvents
Prints info about any events that occur to [[NPC groups]] in the console. Like if an actor in a group was killed, it will print a message of the pointer and class names of both the affected actor, and the group they're in.
#### KAI_DebugNextMovePos
Shows the next position that an NPC wants to move to, marked by a plasma ball graphic.
#### KAI_DebugPrintFlyers
Print information on the flying movement of actors that use [[KAI_MoveTowards()]] with KMT_3D, both from the function itself, and the `KMT_3D_*` sub-functions it calls to move the actor in 3D space. Such as velocity, how far the velocity vector is facing from _TargetPos_'s direction, etc.
#### KAI_DebugObstacleAvoid
Visualize what [[KAI_AvoidObstacles()|AI-functions#KAI_AvoidObstacles]] is doing by showing temporary markers on each position it checked around the caller. Valid positions are a normal colored plasma balls, unreachable positions are red plasma balls, and the final return of the function is a large plasma ball. This CVAR sets how long these markers last before vanishing, and value of 0 turns this off entirely.
#### KAI_Debug3DCornerCheck
Visualize what [[KAI_CheckCorners3D|AI-functions#KAI_CheckCorners3D]] is doing by spawning temporary markers for each position checked for visibility against _Targ_. This CVAR sets how long the markers last in tics, where 0 turns it off entirely.
#### KAI_Debug3DObstacleCheck
Visualizes the traces fired by [[KAI_AvoidObstacles3D|AI-functions#KAI_AvoidObstacles3D]]. Where the plasma ball is the averaged position to go to, green traces are unobstructed ones, and red ones were blocked by something to influence the average. The CVAR is how long the visualization lasts in ticks.
#### KAI_DebugCoverCheck
Prints information and visual traces about [[KAI_HasCoverHere()|Shared-humanoid-and-vehicle-functions#KAI_HasCoverHere]] and [[KAI_FindNearbyCover|Shared-humanoid-and-vehicle-functions#KAI_FindNearbyCover]]. Red traces are the hip level, and white traces are the eye level.

# CCMDs
#### KAI_GetTargetGroups
Prints information about all the groups the actor in front of the player is in, if any, easy way to check for group info from particular actors.
#### KAI_GetTargetHazards
Prints information about all the hazards the actor in front of the player is in range of, if any.
#### KAI_GetThreatLevel
Prints the threat level of the actor in front of the player using the stock AssessThreatLevel() virtual.

# Guides
* [[Loading the library/Using it in your projects]]
* [[Adding support for KAI NPCs to your non-KAI mod]]
* [[Making a simple vehicle NPC]]
* [[Making a custom chase function]]