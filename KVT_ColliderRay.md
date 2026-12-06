# KVT_ColliderRay
Parent class: [[KAI_LOFRaycast]]

## Description
This raycast is fired by [[KVT_Base]] instances that have world collision enabled, and is used to detect if whatever piece of level geometry (or actor) should block the movement of the visual thinker.

## Variables
#### Normal
**Type:** Vector3
The normal of the obstacle the trace found. This is set by _GetNormal()_ as an additional return upon impact.

## Functions
### GetNormal()
#### Function:
Sets the _Normal_ member variable vector of the trace if the trace finds a viable obstacle in its way.

## See also
- [[KVT_Base]]