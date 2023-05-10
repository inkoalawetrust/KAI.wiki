# KAI_Headlight
Parent class: [[DynamicLight|https://zdoom.org/wiki/Classes:DynamicLight]]

Note: Technically this shouldn't be under KAI_BaseVehicle on the sidebar, since it's not a child class of it. But it's only purpose is to be used by vehicles so.

## Description
The class used for the headlights of [[vehicles|KAI_BaseVehicle]]. It's mostly a normal dynamic light actor with some added code to keep it attached to its' vehicle, which is stored in its' _Target_ pointer. Headlights are white by default.

## Variables
#### Active
**Type:** Boolean

Marks the headlight as active when the Activate() and Deactivate() virtuals are called on it by the headlight control functions. Required because [[FDynamicLight's m_Active variable is not exposed to ZScript|https://sourcegraph.com/github.com/ZDoom/gzdoom/-/blob/src/playsim/a_dynlight.h?L281]].
#### Offset
**Type:** Vector3

The offsets of the dynamic light itself, relative to the _KAI_Headlight_ dynamic light. Unlike m_Active above, the function that allows for this IS exposed to ZScript.

#### IsBacklight
**Type:** Boolean

Marks the headlight as being a backlight for the vehicle, if that's the case, then the headlights' angle is rotated 180 degrees.

#### See also
- [[Headlight functions|Vehicle functions#headlight-functions]] (TODO: Add links to the headlight functions heading in [[Vehicle functions]])