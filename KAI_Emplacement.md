# KAI_Emplacement

## Description
This is the base class for emplacements, useful for easily creating static* emplacements, such as turrets, mortars, etc. Emplacements can be used by both [[KAI_Humanoid]] NPCs and players. Emplacements work by morphing NPCs and players into the desired actor, normally a version of the NPC or player manning the emplacement. It's effectively a special reusable morph power up.

*Though they can also be used to make moving things, such as using it as a base for a basic vehicle system, but that's up to you to do.

## Features
### Usable by players and NPCs
Both NPCs AND players are able to use emplacements. _KAI_Humanoid_ NPCs do so by calling _EnterEmplacement()_ on the emplacement, and players can do so by simply pressing use on the emplacement. Players can exit by simply pressing use again, while NPCs can call _ExitEmplacement()_.
### Different morphs for different NPCs
Since emplacements work through morphs. Different NPCs can (And have to, if you have sprites of multiple said NPCs using the emplacement) be morphed into their own unique morph classes to use the emplacement. Which besides allowing different NPCs to visually use the emplacement. Can also be used to give each NPC different behaviors while on the emplacement.
### Fake operators
![](https://github.com/inkoalawetrust/KAI/blob/main/WikiFiles/Emplacements.png)
###### A player with a custom skin and color and an Imp on a turret. Since there's no sprites of either that particular skin or Imp using the turret. The emplacement spawns fake operator sprites of those two operators instead.

If a non-explicitly supported NPC, or player with custom skin, etc. Enters the emplacement. You can have the emplacement spawn a fake VisualThinker, that uses the first valid See: state sprite of the operator it can find. To produce the visual effect of the operator using the emplacement without needing custom sprites. Which is useful for fallback NPC morphs and the likes.

## Flags
#### NoPlayerUse
Prevents players from being able to enter this emplacement.
#### NoNPCUse
Prevents NPCs from being able to use this emplacement.

## Properties
#### NPCFallback
The _KAI_Humanoid_ class the emplacement should morph a non-explicitly supported NPC trying to use it.
#### PlayerMorph
The _[[KAI_EmplacementPlayer]]_ class the emplacement should morph players trying to use it.
#### EnterSound
The sound that should play when an actor enters the emplacement, if any.

## Variables
#### NPCMap
**Type:** [[Map <String, KAI_EmplacementNPC class instance>|https://zdoom.org/wiki/Associative_maps]]

The map list that stores supported NPC class names (As strings), and the KAI_EmplacementNPC class that NPC should morph to when entering the emplacement.
#### Operator
**Type:** Actor pointer

A pointer to THE ORIGINAL player or NPC actor that is on the emplacement, if any. Keep in mind that this is specifically a pointer to the original, unmorphed version of the actor.
#### OperatorMorph
**Type:** Actor pointer

A pointer to the current morph of the NPC or player using the emplacement. That is to say, a pointer to the KAI_EmplacementNPC or KAI_EmplacementPlayer currently manning it.
#### EnterPos
**Type:** Vector3

A Vector3 storing the relative position of the operator from the emplacement at the time that the operator had entered. Used when exiting to put the operator back in the same relative position and orientation they had entered from.

#### HazardList
**Type:** [[KAI_DataToken]]

A pointer to a KAI_DataToken that is given to every emplacement. Its' purpose is to track the hazards around the emplacement. Useful for behaviors such as making NPCs decide not to use the emplacement in question if too dangerous.

## Virtual functions
### EnterEmplacement()
#### Parameters:
- User: The actor entering the emplacement.
#### Return type(s):
- Returns true if _User_ successfully entered the emplacement.
#### Function:
This is a virtual function that handles making players and KAI_Humanoid NPCs enter the emplacement. It handles behavior like morphing the actor, caching the relative position they entered from, setting pointers, transferring health, moving the _User_ to the emplacements' position, etc.

### ExitEmplacement()
#### Function:
Makes the emplacements _Operator_ exit the emplacement. This just unmorphs the actor. The actual status changes are performed by _DoExitEmplacement()_, for reasons specified on that functions' section.

## Functions
### DoExitEmplacement()
#### Function:
Handles the actual status changes of unmorphing the emplacements' operator. This is handled separately from the _ExitEmplacement()_ virtual, being automatically handled in KAI_EmplacementNPCs' and KAI_EmplacementPlayers' built-in PostUnmorph() virtuals. The reason for this is because the operator might unmorph outside of _ExitEmplacement()_ being called. Such as unmorphing because the morphed player or NPC died, or because the duration of the morph effect somehow ran out.
#### Example:
This is the virtual override both KAI_EmplacementNPC and KAI_EmplacementPlayer use to handle exiting emplacements on their own:
```
	Override Void PostUnMorph (Actor Mo, Bool Current)
	{
		Super.PostUnMorph(Mo, Current);
		If (Emplacement) Emplacement.DoExitEmplacement();
	}
```
### AddNPCMorph()
#### Parameters:
- NPCClass: A string of the name of the NPC class that is supported.
- MorphClass: The class instance of KAI_EmplacementNPC that an NPC operator of _NPCClass_ should morph into.
#### Return type(s):
- Returns true if the NPCMap key was successfully added. Returns false alongside a console warning if the _NPCClass_ has already been mapped to a _MorphClass_.
#### Function:
Adds an entry to _NPCMap_ of what KAI_EmplacementNPC to morph _NPCClass_ into if they try entering the emplacement. Used to pass entries for explicitly supported NPCs, PostBeginPlay() would be the most logical time to define new entries at.
#### Example:
This function call will ensure that if a _MyCoolSmartZombie_ tries using the emplacement, they'll do so by morphing into _MyCoolSmartZombieOnATurret_, instead of falling back to the _NPCFallback_ morph, or failing to enter at all if there's no fallback.
```
	Override Void PostBeginPlay()
	{
		Super.PostBeginPlay();
		
		AddNPCMorph("MyCoolSmartZombie", "MyCoolSmartZombieOnATurret");
	}
```
### GetNPCMorph()
#### Parameters:
- NPCClass: The NPC to find a valid morph class of.
#### Return type/Function:
Returns the KAI_EmplacementNPC class to morph _NPCClass_ into during _EnterEmplacement()_'s Morph() call.
#### Example:
This is how _EnterEmplacement()_ uses the function to get the correct NPC to morph the will-be NPC operator into:

`Bool Morbed = User.Morph (Self,PlayerMorph,GetNPCMorph(User.GetClassName()),INT.MAX/2,MRF_UNDOBYDEATH|MRF_LOSEACTUALWEAPON|MRF_FULLHEALTH|MRF_KEEPARMOR,Null,Null);`
### CreateFakeOperator()
#### Parameters:
- Offsets: The coordinates to offset the visual thinker by, relative to the emplacement itself.
#### Return type(s):
- Returns a pointer to the created VisualThinker, if any.
#### Function:
Creates a KAI_EmplacementFakeOperator VisualThinker. To allow the emplacements' operator to sort-of appear to be using the emplacement without requiring custom graphics of said operator using the emplacement. This can be useful for cases such as:
- An _NPCFallback_ that can make just about any NPC sort-of appear to be using the emplacement, even if you've got no custom sprites of them actually manning said emplacement.
- For that matter, it can also be used for custom NPC morphs too. If you got no sprites of that particular NPC using it. Like if you've got a `SmartBaron` you want using some kind of stationary demonic weapon, but have no sprites of them doing so for their `SmartBaronHellCasterMorph` emplacement.
- It can be useful for player emplacement morphs in particular. Specifically if the player in question has a custom skin, and you have no sprites of said skin actually using your emplacement (i.e you only have sprites of the normal player class and/or specific skins only). This could be used to have the players' unsupported skin appear to be using the emplacement.

# KAI_EmplacementFakeOperator
## Description
This is a visual thinker that purely serves as a visual effect to make emplacements appear to be getting used by their operator, without requiring custom sprites of the operator on said emplacement for the emplacement morph. The visual thinker works by trying to rip the first valid sprite it can find in the See: state of the emplacements' operator. And setting its' graphic to that sprite. While also accounting for sprite rotations relative to the camera, and any player skins that may be in use by the operator, if the operator is a player.

## Variables
#### Offsets
**Type:** Vector3
The coordinates relative to the emplacement, that the visual thinker warps around. Used to offset where it visually appears.
#### Operator
**Type:** Actor pointer
A pointer to the original, unmorphed actor that is using the emplacement. This is the actor whose sprite the thinker rips in PostBeginPlay().
#### Emplacement
**Type:** KAI_Emplacement pointer
A pointer to the emplacement the thinker is part of.
#### SpriteState
**Type:** State
The state whose _Sprite_ the thinker has determined it should rip.
#### PlayerSkinID
**Type:** Integer
The ID of the player skin that the player operator was using when they entered the emplacement. Used by [[GetSpriteTexture()|https://zdoom.org/wiki/GetSpriteTexture]] to rip the correct player skin. Only used and useful if the _Operator_ is actually a player.

## Functions
### FakeOpGetSpriteAngle()
#### Parameters:
- CamPos: The position of the players' viewpoint.
- SixteenAngles: If the function should return 16 cardinal directions (For 16-angled sprites) instead of the normal 8.
#### Return type(s):
- Returns a sprite rotation for [[GetSpriteTexture()|https://zdoom.org/wiki/GetSpriteTexture]] to use.
#### Function:
This function replicates the native rendering code for getting the correct sprite rotation for an actor sprite to render, based on the position of the viewport. Used to make the visual thinker have actor-like sprite rotations. Since it rips actor sprites.

## See also
- [[Emplacements]]
- [[OnEmplacementEnter|KAI_Humanoid#onemplacemententer]]
- [[OnEmplacementExit|KAI_Humanoid#onemplacementexit]]