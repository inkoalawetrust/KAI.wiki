# KAI_EventHandler

_KAI_EventHandler_ is the basic [[event handler|https://zdoom.org/wiki/Events_and_handlers]] of the KAI library. Currently, it's only purpose is keeping track of all projectiles currently flying around in the map and vehicles.

## Variables
#### ProjectileList
**Type:** Dynamic actor array

Stores pointers to every projectile currently in the map that hasn't vanished or died/exploded yet. The array can be iterated through to check every projectile in the map as easily as this:

```
		ForEach (Proj : KAIHandler.ProjectileList)
		{
			//Run code here. Proj can be whatever pointer name you want to give to the currently iterated projectile.
		}
```
#### ProjectileList
**Type:** Dynamic [[KAI_BaseVehicle]] array

Stores pointers to every KAI vehicle in the map, vehicles are only removed from the array once destroyed, so dead vehicles still stay in.

## Methods
### AddToProjectileList ()
#### Parameters:
- What: What actor to add to the _ProjectileList_ array ?
#### Function:
Used to add projectiles to the projectile list. The actor in question must be a [[+MISSILE|https://zdoom.org/wiki/Actor_flags#MISSILE]] and do more than 0 damage. There shouldn't really be any reason to use this function, since it's already automatically handled every time an actor spawns.
### RemoveFromProjectileList ()
#### Parameters:
- What: What actor to remove from the _ProjectileList_ array ?
#### Function:
Removes the specified actor from the projectile list if it was present there.
### RemoveFromVehicleList ()
#### Parameters:
- Who: What vehicle to remove from the _AllVehicles_ array ?
#### Function:
Removes a vehicle from the _AllVehicles_ array. Must be a descendant of [[KAI_BaseVehicle]].

## See also
- [[KAI_Actor]]