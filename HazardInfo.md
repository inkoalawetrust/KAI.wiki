## Description

This is the data container which contains the information for a singular hazard. [[KAI NPCs can store any arbitrary number of these|KAI_Actor#hazards]] when given to them, as can [[KAI_DataTokens for non KAI actors|KAI_DataToken#hazards]]. This data does nothing on its' own, it's up to the NPCs themselves to decide what to do with this information, like if they should run away from the biggest threat on the list.

## Variables
#### Position
The Vector3 position that is the origin of the hazard. If this is meant to be empty, don't forget to pass its' value as (Double.NaN, Double.NaN, Double.NaN).
#### Origin
The actor that is the origin of the hazard, if any. Like in the case of direct actor hazards (Necessary) or attack hazards (Where origin is the will-be attacker).
#### Range
The range of the hazard. By default, NPCs will remove the entry from their _Hazards_ array if the _Origin_ or _Position_ are further than this distance.
#### Type
What type of hazard is this ?
##### HAZARD_NONE
The hazard has no type in particular, for non-specific hazards I suggest instead using the below type.
##### HAZARD_OTHER
This is a miscellaneous hazard, AKA it doesn't fall under any of the predefined types.
##### HAZARD_WORLD
This is an environmental hazard, useful to discern if the hazard in question is say, a crushing polyobject that's closing in, a crushing floor, etc. For these hazard types you should use the _Position_ vector to specify their origin.
##### HAZARD_ACTOR
An actor is a hazard itself, e.g a boss that emits a hazard of this type when activating a harmful defensive forcefield. For this type you can just use the _Origin_ pointer, and have it point to the source of the hazard of course, and just use that as the source of the danger.
##### HAZARD_ATTACK
The hazard is not exactly an actor itself, but rather an attack originating from an actor, like a Cyberdemon that is about to, or is currently firing, in which case, the hazard zone would warp to wherever he is aiming. For this type, you should use the _Origin_ pointer as the source of the hazard (The attacker), while the _Position_ vector is where the attack will actually go (And where the NPC should stay away from if you want them to run).
#### Level
How big of a threat is this hazard ? This is similar to the [[threat levels|Threat assessment]].
* HAZARD_HARMLESS: The hazard is harmless.
* HAZARD_VERYLOW: The hazard isn't super dangerous (e.g a very weak damaging floor ?).
* HAZARD_LOW: The hazard is weak (e.g a trap that only does 4-6 damage per hit)
* HAZARD_MEDIUM: This is an average hazard (e.g a sector doing ~10 damage to monsters, a relatively weak crusher, etc)
* HAZARD_LARGE: This is a major hazard (e.g a very damaging crusher, a large pit with fall damage enabled, very harmfull floors (20+ damage), etc)
* HAZARD_HUGE: This is a huge hazard.
* HAZARD_APOLLYON: This hazard should be avoided at all costs.
#### Flags
Attributes that inform how the hazard is supposed to work, these generally have to be obeyed by the NPC itself that has a reference to the HazardInfo.
* HAZ_NOSIGHT: This hazard should be avoided even if it's out of sight. Meaning that when NPCs are checking if they should avoid it, they can skip any potential sight checks. Used by point hazards.
* HAZ_SECTOR: The sector itself is a hazard, that being the sector found at _Position_, as opposed to a specific point. This flags makes HAZ_NOSIGHT irrelevant.
#### CustomTags
A string array, where each string element can be any arbitrary custom tag you want. Useful for mods, such as for passing more specific information, like marking a hazard as "Nukage" and "Toxic", or being able to mark a HAZARD_ATTACK-type point hazard as "Explosive" to specify that it's an explosive attack, where _Range_ is the blast radius.

### Functions
In addition to the actual hazard data, _HazardInfo_ includes a few static functions that can be called from anywhere.
#### GiveHazard()
##### Parameters:
- Other: The actor that the hazard will be passed to.
- Hazard: The HazardInfo to pass to the _Other_ actor.
##### Function:
Pass a hazard to an individual valid actor (Either a KAI_Actor or an actor with a [[KAI_DataToken]]).
##### Return:
Returns true if the _Hazard_ is successfully passed.
#### EmitHazard()
##### Parameters:
- Source: The actor that is the origin of the hazard zone. And also the actor marked as the hazards' _Origin_.
- Range: The range of the hazard zone (Both the range in which the _HazardInfo_ is given to eligible actor, and the value of its' _Range_ variable.)
- Type: The type of the hazard.
- HazLevel: How big the danger is.
- Flags: The hazards' attributes.
- Tags: The hazards' custom tags, this is an array of strings to pass as its' _CustomTags_.
- Pos: The position that is the origin of the hazard. Set as the hazards' _Position_.
- UsePos: Instead of using the _Source_ as the origin of the hazard zone, use the _Pos_ parameter itself. This is especially useful for attack type hazards, where the _Position_ is just where the attack goes and the _Source_/_Origin_ its' shooter, allowing the function to emit from where the attack will hit instead.
##### Function:
Creates a _HazardInfo_ with the specified parameters. And emits it to every KAI NPC around _Source_ using a blockmap iterator, or if _UsePos_ is enabled, around the _Pos_.
#### AreHazardsIdentical()
##### Parameters:
- Haz1, Haz2: The 2 _HazardInfo_ classes to compare.
##### Function:
Checks if _Haz1_ and _Haz2_ have the exact same data. Incredibly useful and practically necessary for when passing hazards to NPCs (Especially if doing so constantly), so that the emitter will not keep giving NPCs duplicate _HazardInfo_ entries.
##### Return:
Returns true if both _HazardInfo_ entries have the same data.
#### PrintHazardInfo()
##### Function:
Prints out all information about the hazard its' called from, including ranges, levels, types, positions, pointers, and any custom tags the hazard has, among other things. Useful for debugging.

## See also
- [[Hazard system]]