# KAI_Math
_KAI_Math_ is a non-mixin container class, that has several math-related functions stored into it. These functions are all [[clearscoped|https://zdoom.org/wiki/ZScript_variables#Scope_Modifiers]] and [[static|https://zdoom.org/wiki/ZScript_variables#Static]], allowing them to be called from nearly anywhere in ZScript as needed.

### LerpValue()
#### Parameters:
- V1, V2: The two values to interpolate between.
- Time: The span of time to interpolate _V1_ into _V2_ over time.
#### Return type(s):
- Returns the interpolated value between _V1_ and _V2_.
#### Function:
[[Linearly interpolates|https://en.wikipedia.org/wiki/Linear_interpolation]] between two values, produce a smoothed blend of the two.
### LinearMap()
#### Parameters:
- Val: The value to map.
- O_Min, O_Max, N_Min, N_Max: Information needed.
#### Return type(s):
- Returns a linear mapped value as a double.
#### Function:
Remap _Val_ from the <o_min, o_max> range to the <n_min, n_max> range. (This was written by RaveYard, not me (inkoalwetrust), so I don't know what it means.)
### Distance3DLine()
#### Parameters:
- A, B: The two Vector3s the line is made out of.
- C: The coordinate point to check.
#### Return type(s):
- How far away _C_ is from the line formed by _A_ and _B_.
#### Function:
Creates a line using _A_ and _B_ as the ends. Then calculates the lines' distance from _C_.
### Vec3OffsetRelative()
#### Parameters:
- Other: The actor to offset from.
- Offs: The offsets relative to the _Other_ actor.
- NoPortal: Should the function not account for static portals ? Default is false.
- Flags: The flags to pass to the function.
   - V3R_NOANGLE: Do not account for the _Other_'s angle.
   - V3R_NOPITCH: Do not account for the _Other_'s pitch.
   - V3R_NOROLL: Do not account for the _Other_'s roll.
   - V3R_ANGLEONLY: Implies V3R_NOPITCH and V3R_NOROLL. This is what [[vehicle turrets|KAI_BaseTurret]] use to keep themselves attached on their [[vehicles|KAI_BaseVehicle]].
#### Return type(s):
- Returns a position coordinate that was offset relative to _Other_'s facing direction.
#### Function:
This function returns a position relative to the angle that _Other_ is facing, with the specified offsets. This function behaves similarly to the offsets in [[A_Warp()|https://zdoom.org/wiki/A_Warp]]. In fact, the function is primarily used by the KAI library to act like a cheaper A_Warp() alongside [[SetOrigin()|https://zdoom.org/wiki/SetOrigin]].
#### Example
If this code is put on an actor class, and the actor has a master, then it will attach itself on top of its' masters' hitbox, 128 units forward relative to the masters' origin, effectively attaching in front of it.
```php
	Override Void Tick()
	{
		Super.Tick();
		If (IsFrozen()) Return;
		If (Master) SetOrigin (KAI_Math.Vec3OffsetRelative(Master,(128,0,Master.Height)),True);
	}
```
### Vec3OffsetRelative2()
#### Parameters:
- OtherPos: The actor to offset from.
- Offs: The offsets relative to _OtherPos_.
- Angles: The angle, pitch, roll (In that vector member order) that _OtherPos_ is aimed at towards _Offs_.
- NoPortal: Should the function not account for static portals ? Default is false.
#### Return type(s):
- Returns a position coordinate that was offset relative to _OtherPos_ and the _Angles_ vector passed to it..
#### Function:
Works like Vec3OffsetRelative, except that it only works with vector positions, and the aiming direction of _OtherPos_ is directly specified by passing values to _Angles_.
### AngleToVector3D()
#### Parameters:
- Angle: The angle to check at.
- Pitch: The pitch to check at.
- Len: How far the check extends, default is 1.0.
#### Return type(s):
- Returns the Vector3 position that _Angle_ and _Pitch_ are facing at _Length_ map units away.
#### Function:
Works like the native [[AngleToVector()|https://zdoom.org/wiki/AngleToVector]], but also accounts for pitch.
### IsEmptyVector3()
#### Parameters:
- Vec: The vector variable to check
#### Return type(s):
- Returns true if _Vec_ is null/NaN, false otherwise.
#### Function:
This function checks if _Vec_ is null, that is to say, its' value is (Double.NaN,Double.NaN,Double.NaN), or -2147483647 on each member, NOT (0,0,0).
### IsZeroVector3()
#### Parameters:
- Vec: The vector variable to check
#### Return type(s):
- Returns true if all members of _Vec_ are 0, false otherwise.
#### Function:
Checks if _Vec_ is (0,0,0).
### RotateAround()
#### Parameters:
- Origin: The non (0,0) origin to rotate _Vec_ around.
- Vec: The vector to rotate around _Origin_.
- Angle: The angle to rotate _Vec_ by.
#### Return type(s):
- The _Vec_ rotated X angles around _Origin_
#### Function:
Rotates a vector around a relative origin, as opposed to [[RotateVector()|https://zdoom.org/wiki/RotateVector]], which only rotates vectors relative to the world origin itself, and which this function is a wrapper for.
### GetNearestCardinalAngle()
#### Parameters:
- Angle: The angle to snap.
- SixteenAngles: If the returned angle should snap in 16 increments, for 16-angled sprites.
#### Return type(s):
- A normalized angle that matches the nearest sprite angle.
#### Function:
This takes the specified angle (like an actors' angle), and returns the [[sprite angle|https://zdoom.org/wiki/Sprite#Angles]] that angle is the closest to. For example, if the angle is currently 78 degrees, the function will return a 90 degree angle, since that's the closest sprite angle.