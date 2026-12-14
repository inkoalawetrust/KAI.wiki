# KAI_Headlight
Parent class: [[DynamicLight|https://zdoom.org/wiki/Classes:DynamicLight]]

## Description
The class spawned and used by the [[KAI_HeadlightSystem]] behavior. It's mostly a normal dynamic light actor with some added code to keep it attached to its' vehicle, which is stored in its' _Target_ pointer. Headlights are white by default. It can be inherited to create custom headlights that a KAI_HeadlightSystem then creates and uses.

## Variables
#### Behavior
**Type:** [[KAI_HeadlightSystem]] pointer

A pointer to the headlight system instance this light is part of, if any. This is used to get information like only updating the headlight when the system is enabled. And can be useful if you are making custom headlights by allowing you to get other data, like aiming the headlight at the target of the system's owner.
#### Offset
**Type:** Vector3

The offsets of the dynamic light itself, relative to the _KAI_Headlight_ dynamic light. Used to pass offsets to DynamicLight's SetOffsets() method once the headlight spawns.

#### IsBacklight
**Type:** Boolean

Marks the headlight as being a backlight for the vehicle, if that's the case, then the headlights' angle is rotated 180 degrees.

#### UseSpriteRotation
**Type:** Boolean

Makes the headlight additionally take its targets' [[SpriteRotation|https://zdoom.org/wiki/Actor_properties#SpriteRotation]] into account when warping to it.

#### UseCardinalAngles
**Type:** Boolean

Snaps the headlights' angle to the nearest [[sprite angle|https://zdoom.org/wiki/Sprite#Angles]] out of 8 cardinal angles. So that the headlights take the limited amount of sprite rotations into account and match them.

#### SixteenAngles
**Type:** Boolean

Used in conjunction with _UseCardinalAngles_ to snap to the nearest of 16 cardinal angles instead of 8. Used for 16 angle sprites, like the ones that could be ideal for large vehicles like tanks.

#### See also
- [[KAI_HeadlightSystem]]