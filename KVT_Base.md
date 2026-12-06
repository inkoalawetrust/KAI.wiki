# KVT_Base
Parent class: VisualThinker

## Description
A custom visual thinker base. It functions just like VisualThinker except for the addition of basic physics, which can be toggled on and off using custom flags. The physics can be useful for small objects that require simple physics but not the full overhead of actor instances, like:
- Bullet casings.
- Small gibs.
- Falling sparks.
- Other small physical particles like dirt.

>[!TIP]
>As a rule of thumb, it's best to simply use the native visual thinker for the cheapest particles. But this base class is useful if you need its features.

>[!IMPORTANT]
>KVT_Base's collision is point-based instead of using a bounding box. So it works best for objects that are supposed to be small and have little volume. So it wouldn't work as well for say, a large piece of debris, but could work for small gibs.

## Variables
#### KVTFlags
**Type:** Integer (enum flag field)

The flags that determine the VT's behavior. The following flags are available.
- KVT_COLLIDER: Fires a [[hitscan|KVT_ColliderRay]] every tick at the direction and magnitude of the VT's _Vel_ to determine if an obstacle (such as a sector plane, 3D floor, actor, or 3D midtex) is in front of the VT. If a obstacle is in the way, the VT will have its velocity set to zero instead of clipping through.
- KVT_GRAVITY: Drops the VT every tick using the same gravity formula as actors, can work even if the VT's _CurSector_ is null (by not factoring sector gravity).

#### Ray
**Type:** [[KVT_ColliderRay]] pointer

Stores a pointer to a _KVT_ColliderRay_ instance, to save on the additional overhead of creating a new instance every tick.

#### Owner
**Type:** Actor pointer

Stores a pointer to an actor for the _Ray_ to ignore when tracing. This is useful for situations like an actor spills gibs which you don't want to get stuck inside the actor.