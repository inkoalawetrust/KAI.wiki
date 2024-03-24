All NPCs in the library share a set of common [[virtual functions|https://zdoom.org/wiki/ZScript_virtual_functions]]. Which allow them to define custom behaviors on a per-class basis. Like for defining custom attack decision code without having to create your own chase function from scratch.

### UserVariableDefaults()
#### Parameters:
- None
#### Return type(s):
- None
#### Function:
Used to set the actors' default [[user variable|https://zdoom.org/wiki/Using_user_variables_in_ZScript]] values, for variables that did not have a custom value passed to them in the editor. GZDoom already has a [[//$UserDefaultValue editor key|https://zdoom.org/wiki/Editor_keys]]. However only works for actors spawned by the map. While this function allows for values to also be set for actors spawned by ACS or the console.
#### Example:
Say your NPC has a User_SpecialAttackChance variable, allowing mappers to define how likely the actor is to do a special attack. The default chance should be 24 out of 255 for [[every time it attacks|https://github.com/inkoalawetrust/KAI/wiki/Virtual-functions#shouldattack]]. //$UserDefaultValue can set the default value for NPCs placed on the map. But the default value will be kept to 0 for NPCs spawned through ACS, or the console.
```php
	//$UserDefaultValue 24
	Int User_SpecialAttackChance; //How often does the NPC do its' AOE attack ?
```
This is where UserVariableDefaults() helps:
```php
	Override Void UserVariableDefaults()
	{
		If (User_SpecialAttackChance == 0) User_SpecialAttackChance = 24; //Default AOE chance.
	}
```
### CanAttack()
#### Parameters:
- None
#### Return type(s):
- True or false.
#### Function:
Returns whether or not the NPC can currently attack, by default it just checks if the actor has a missile or melee state, is not dead, and is not in [[a SECF_NOATTACK sector|https://zdoom.org/wiki/Structs:Sector#:~:text=uint-,Flags,-%2D%20Contains%20flags%20related]]. More or less vanilla behavior.
### ShouldAttack()
#### Parameters:
- NoStateJump: If true, the actor should not jump to any state even if the function returns true. This needs to manually be obeyed by overrides to this virtual.
#### Return type(s):
- Returns true if the actor should attack, and also makes them actually enter the intended attack state if _NoStateJump_ is off.
#### Function:
This virtual is the attack decision code of KAI NPCs. By default, it is to be used by [[chase functions]] to determine what attack the NPC should perform, if any, and make them actually go to that state. Overriding it allows for custom attack decision code on a per-actor basis, without needing to write new chase functions or other hacks.
#### Default behavior:
By default, this virtual is a mostly direct ZScript rip of [[A_Chase's attack decision code|https://sourcegraph.com/github.com/ZDoom/gzdoom/-/blob/src/playsim/p_enemy.cpp?L2568-2602]]. So naturally, it behaves the same as well.
### OnWander()
#### Parameters:
- None
#### Return type(s):
- Returns true or false, if it returns false, the rest of KAI_Wander() is not called.
#### Function:
Allows executing code every time [[KAI_Wander()|https://github.com/inkoalawetrust/KAI/wiki/Movement-functions#kai_wander]] is called, or aborting the functions' execution.
### GetAttackLocation()
#### Parameters:
- None
#### Return type(s):
- Returns a Vector3 coordinate to the location at which the NPC is going to attack.
#### Function:
Used to determine where the NPC is going to attack at.
#### Default behavior:
If the NPC has a target, it returns their position, otherwise it returns a null vector*.
### IsActorHostile()
Note: This is a [ClearScope](https://zdoom.org/wiki/ZScript_variables#Scope_Modifiers) function. So that it can be called from [[KAI_LOFRaycast]] as well.
#### Parameters:
- Other: The actor to check if it is hostile.
#### Return type(s):
- Returns true if _Other_ is hostile, false otherwise
#### Function:
Checks if the _Other_ actor is an enemy to the calling KAI NPC or not. Can be used to give NPCs different conditions for if another actor is an enemy or not. Like for making an enemy NPC that doesn't always consider other NPCs to not be hostile like [[IsHostile()|https://zdoom.org/wiki/IsHostile]] does.
#### Default behavior:
Just calls IsHostile() by default.
### HandleNPCGroupEvent()
#### Parameters:
- EventType: The event type that affected the group the NPC is in. To get the group event enums, either do KAI_NPCGroup.GRPEVNT_WHATEVER or WhatGroup.GRPEVNT_WHATEVER.
- Affected: The actor that was affected by the event that struck the group, such as the actor that joined or left the group.
- WhatGroup: What specific group that the NPC is in was affected by this event ?
#### Function:
Called when an NPC group that the NPC is in is struck by an event, as long as the group doesn't have the NPCGRP_NOMEMBERALERT flag. Useful for making individual NPCs react to events on their own, like getting mad if a specific group member dies, or saying something when a new member joins.
#### Default behavior:
Does nothing if the event type is GRPEVNT_NONE, the _Affected_ pointer is null, or the NPC itself is dead. These checks should usually be added as quick checks when you override this function.
```
		If (EventType == KAI_NPCGroup.GRPEVNT_NONE || !Affected || IsDead(Self))
			Return;
```
### AssessThreatLevel()
#### Parameters:
- Other: The actor whose threat level should be assessed.
- CheckPlayers: Should players be returned as THREAT_UNSTOPPABLE if they have buddha or god mode. Or be automatically returned as THREAT_DANGEROUS otherwise ? Default is true.
#### Return type(s):
- Returns a threat level as an enum value.
#### Function:
Determines how dangerous the _Other_ actor is. For more information, check the [[AssessThreatLevel()]] article.

*A vector with a value of (Double.NaN,Double.NaN,Double.NaN), or -2147483647 on each member. Which is returned as an empty Vector3 by [[IsEmptyVector3|https://github.com/inkoalawetrust/KAI/wiki/KAI_Math#isemptyvector3]].