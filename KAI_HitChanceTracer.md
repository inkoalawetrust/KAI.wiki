# KAI_HitChanceTracer
Parent class: [[KAI_LOFRaycast]]

## Description
This raycast is fired by [[the Smart check of DetermineHitChance()|Shared-humanoid-and-vehicle-functions#determinehitchance]], and is used to detect which of an NPCs' projectiles or hitscans will hit their target. As a smarter alternative to hardcoded distance checks like `If (Distance <= 123)`.

## Variables
#### Success
**Type:** Boolean

If true, then that means that one of the tracers' Trace() calls successfully hit an enemy. This boolean is counted, and then reset by DetermineHitChance() for the next Trace().

#### HostilesToo
**Type:** Boolean

If true, then any actor hostile to the tracers' _Shooter_ will also be counted as a _Success_, instead of only counting hits to the _Other_ actor itself as successful.

#### ThruHostiles
**Type:** Boolean

Used in conjunction with _HostilesToo_, adds any hostile actors (Including _Other_) to the _Mobjs_ array, so that they will be ignored by subsequent Trace() calls. This can be used to further increase the successful hits if the NPC is firing inside a crowd of enemies.