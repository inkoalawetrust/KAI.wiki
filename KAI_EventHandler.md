# KAI_EventHandler

_KAI_EventHandler_ is the basic [[event handler|https://zdoom.org/wiki/Events_and_handlers]] of the KAI library. It is used for tasks like parsing custom lumps, storing lists of all projectiles and vehicles in the map, all NPC groups, voice definitions, etc.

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
#### AllVehicles
**Type:** Dynamic [[KAI_BaseVehicle]] array

Stores pointers to every KAI vehicle in the map, vehicles are only removed from the array once destroyed, so dead vehicles still stay in.

#### NPCGroups
**Type:** [[Associative map|https://zdoom.org/wiki/Associative_maps]] with <Int,[[KAI_NPCGroup]]> pairs.
> [!NOTE]
> The Key 0 is treated as a reserved value that means "no group key" internally. So it should never have a Value pair.

An associative map that stores references to all [[NPC groups]] in the level. The event handler also runs a "janitor" operation once every few seconds, to remove any groups still in the map, but that have no members in them.

#### NPCVoices
**Type:** Dynamic [[KAI_Voice]] array
> [!IMPORTANT]
> This array is [transient](https://zdoom.org/wiki/ZScript_data_types#Transient), which means that it is wiped when the game ends, so that the voice definitions can be parsed again for any updates. So any KAI_Voice entries that don't have any pointer elsewhere will be destroyed!

An array that stores a pointer to every KAI_Voice definition parsed by the [[library|Voice-system#kai_voices]].

## Methods
> [!NOTE]
> This section does NOT document the code used by the [[KAI_VOICES|Voice-system#kai_voices]] parser, since it's not all that relevant for mod development, for that info, check the source code in Voices.zsc yourself.
### AddToProjectileList ()
#### Parameters:
- What: What actor to add to the _ProjectileList_ array ?
- Force: Forcibly add _What_ into the array, even if it's not a damaging projectile. Use at your own peril.
#### Function:
Used to add projectiles to the projectile list. The actor in question must be a [[+MISSILE|https://zdoom.org/wiki/Actor_flags#MISSILE]] and do more than 0 damage. There shouldn't really be any reason to use this function, since it's already automatically handled every time an actor spawns.
### RemoveFromProjectileList ()
#### Parameters:
- What: What actor to remove from the _ProjectileList_ array ?
- Force: Forcibly remove _What_ from the array, even if it's not a projectile. Use at your own peril, but generally this'll be used if you force-added a non-projectile in there.
#### Function:
Removes the specified actor from the projectile list if it was present there.
### RemoveFromVehicleList ()
#### Parameters:
- Who: What vehicle to remove from the _AllVehicles_ array ?
#### Function:
Removes a vehicle from the _AllVehicles_ array. Must be a descendant of [[KAI_BaseVehicle]]. Again, little reason to use this directly most of the time.
### AddNPCGroup()
#### Parameters:
- Group: The [[KAI_NPCGroup]] instance to add.
#### Function:
Handles adding NPC group classes into the _NPCGroups_ map, primarily assigning them a random integer ID to be put in.
> [!CAUTION]
> THIS FUNCTION SHOULD NOT HAVE TO BE CALLED MANUALLY, AS IT SHOULD BE HANDLED BY CREATEGROUP() ALREADY.
### FindNPCGroupByID()
#### Parameters:
- The ID to search for in _NPCGroups_
#### Function:
Finds an NPC group, if any, based on it's ID (Key pair in _NPCGroups_). Basically a wrapper for [[GetIfExists()|https://zdoom.org/wiki/Associative_maps#Map_functions]]
#### Return:
Returns a pointer to the NPC group.
### FindNPCGroupsByName()
#### Parameters:
- GroupName: The cosmetic name to check if any groups have.
- CaseSensitive: Should the string check be case sensitive ? For example, if it's not, both "Meal Team Six" and "meal team six" will be returned.
- Groups: The KAI_NPCGroup array that must be passed by reference. All groups the function finds with the specified _GroupName_ will be added to the array pointer passed here.
#### Function:
Finds all NPC groups in the level that have the specified cosmetic group name.
#### Return:
Returns true if any groups with that name were found. The actual return is the _Groups_ array that must be passed by reference.
### NPCGroupEventHandler()
#### Parameters:
- EventType: The type of event to emit to all the relevant groups. A list of possible group event types can be seen here. (TODO: Add link to the group events enum once I write the KAI_NPCGroup page)
- Affected: The actor that was affected by the specified _EventType_.
#### Function:
Handles the generic WorldThingDestroyed/Revived/Died events built into ZScript, by alerting the groups _Affected_ is in of them, like if _Affected_ is revived. All groups they're in will receive GRPEVNT_REVIVAL.
> [!CAUTION]
> THERE IS LITTLE REASON TO CALL THIS FUNCTION ON YOUR OWN.
### GetNPCVoice()
#### Parameters:
- Name: The name of the voice pack to look for.
#### Function:
Looks through the _NPCVoices_ array to find the NPC group with a name that matches _Name_. Useful for accessing whatever voice pack(s) an NPC is supposed to have access to.
#### Return:
- A [[KAI_Voice]] pointer to the found group.
### GetNPCVoiceList()
#### Parameters:
- Sounds: The array to output the found sounds in. This is the actual function return.
- Type: The voice type to retrieve the sound entries of.
- Voice: The sound pack to retrieve them from.
- CustomType: The custom voice type to look for in the _Voice_ pack, if the custom type is not found, the function will instead look for the default _Type_ passed as a fallback.
#### Function:
Searches for the specified voice _Type_ or _CustomType_ inside the specified KAI_Voice entry. Then copies the sound files defined in that voice type into the _Sounds_ array.
#### Return:
The _Sounds_ array is the return, put a pointer to a _Sound_ type array there. And the array will be filled with those sounds.

## See also
- [[KAI_Actor]]