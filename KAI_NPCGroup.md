## Description
This class is a data container that contains and keeps track of info pertaining to [[NPC groups]]. Allowing KAI NPCs (And non-KAI NPCs, through [[KAI_DataToken]]) to access and modify group data, and inform them how to act when in group, like what to do when a member joins, or behave differently based on the class of the leader. All instances of KAI_NPCGroup are stored in an [[NPCGroups associative map in KAI_EventHandler|KAI_EventHandler#npcgroups]]. Make sure to read the functions section, as a lot of the variables in this class are not meant to be changed directly.

## Creating a group
The best and only proper way to create a group is using the CreateGroup() function detailed below. As it handles tasks like setting variables, adding the group to the group map, etc. If you create an NPC group without using this function, you're on your own to handle it.

## Making new group classes
Of course, you will possibly want to create your own custom group class that has its' own data besides built in functionality like giving your group different existing behavior flags. The CreateGroup() function should also handle that, just pass a different class name in the _GroupClass_ parameter, for initializing custom data, such as giving your group different icons from the default ones, you can use the Pre and/or PostInitialize() virtuals, which CreateGroup() calls when making a new group instance.

## Group events
When events concerning the group occur, such as generic events like an actor (That's a member) dying, or group-specific events like the leader changing. A event alert will be fired, to allow the group to decide what it should do about that event, such as for making a group class that removes dead members. In addition, if NPCGRP_NOMEMBERALERT is false, the group can also alert any KAI NPCs (ONLY KAI NPCs) in the group of the event through [[HandleNPCGroupEvent|Virtual functions#HandleNPCGroupEvent]].

## Group icons
Groups also have icons by default. The graphics used by these icons and their scale can be customized. The icons signify attributes like if the member is the leader or not, and if they're a player, and if they're dead or alive. Group icons will hover over the actual height of the current sprite the member they're attached to is using, NOT that members' physics height. Group icons can be disabled during group creation.

## Variables
#### Handler
**Type:** [[Pointer to KAI_EventHandler|KAI_EventHandler]]

Has the same purpose and behavior as the [[KAIHandler|KAI_Actor#kaihandler]] variable does on KAI_Actor. Allowing the group to have easy access to the library's event handler for tasks like accessing the _NPCGroups_ map quickly and calling functions like FindNPCGroupsByName().
#### GroupName
**Type:** String

The name of the NPC group, this is purely cosmetic and has no bearing on how NPC groups function unless you make it so in your usage of the NPC group feature. NPC groups can be found by name using [[FindGroupByName()|KAI_EventHandler#findnpcgroupsbyname]] too.

#### Members
**Type:** Dynamic array

An array of all the actors that are members of the group. This is an _Actor_ array, it's not limited to only KAI NPCs, so non KAI NPCs and players can also be members of a group. Non-KAI members have local access to the groups they're in through [[KAI_DataToken]]. However using this info will require a hard dependency to the library.

#### Leader
**Type:** Pointer
A pointer to the actor that is the leader of this group. Pretty much no group should just have no leader.

#### Flags
**Type:** Integer
The flags that determine the behavior of this group, this can only be read using GetNPCGroupFlags() and changed with ChangeNPCGroupFlags(). Possible flags are:
* NPCGRP_EVERYONEDIED: Turned on when all members are dead, useful for quickly check if that is the case.
* NPCGRP_NOMEMBERALERT: KAI NPCs in the group will not be individually alert of any events affecting the group.
* NPCGRP_NOICONS: The group will not render and update icons over the members' heads. The icon visual thinkers will still spawn, but simply become dormant until this flag is disabled.

#### MemberIcon, DeadMemberIcon, LeaderIcon, DeadLeaderIcon, PlayerIcon, DeadPlayerIcon
**Type:** TextureIDs

The TextureID variables to the graphics to use for the group icons. The variable names should be self explanatory, MemberIcon is for standard members, LeaderIcon is for the groups' leader, and PlayerIcon is a special indicator for group members that are players. The Dead* variables are the graphics to use when the member with those icons is killed.

#### IconScale
**Type:** Vector2

The XY scale to use for the icons, can be used to resize icons, such as if they're too high resolution.

#### GroupIcons
**Type:** Dynamic array

An array storing references to all the KAI_GroupIcon visual thinkers that are attached to members of the group, used by UpdateGroupIcons() to know what icons to find.

## Functions
#### ChangeNPCGroupFlags()
##### Parameters:
- Set: The flags to set to the group.
- Remove: The flags to remove from the group.
##### Function:
Sets the groups' flags. This is the only way to change the _Flags_ variable.
#### GetNPCGroupFlags()
##### Return:
Returns the groups' _Flags_ field/variable.
#### AddGroupIcon()
NOTE: This function has no reason to be used on its' own, as group icons are already created when an NPC is added to the group.
##### Parameters:
- ToWho: The actor to attach the icon to.
##### Function:
Creates a KAI_GroupIcon, attaches it to _ToWho_, and passes the groups' icon TextureIDs to it.
##### Return:
Returns a pointer to the KAI_GroupIcon created, in addition to automatically adding it to the groups' _GroupIcons_ array.
#### RemoveGroupIcon()
Note: There's no reason to use this function manually, group icons use it to remove themselves from _GroupIcons_ when they're destroyed, such as if their assigned actor is erased from existence.
##### Parameters:
- Icon: The KAI_GroupIcon to find and remove.
##### Function:
Searches for _Icon_ in the _GroupIcons_ array, and if found, removes its' entry from the array. This does not destroy the icon itself.
#### UpdateGroupIcons()
##### Function:
Iterates through the _GroupIcons_ array and updates the graphic each icon uses based on if each actor is dead, or the group leader.
#### PrintGroupInfo()
##### Parameters:
- DontPrint: Do not print the group info to the console.
- ColorCode: The [[color code|https://zdoom.org/wiki/Text_colors]] to color the debug text with. Default is "l" (No coloring)
##### Function:
Prints debug information about the groups' data, such as all of its members' pointers, class names, if they're dead, not a KAI NPCs, a player, etc.
##### Return:
Returns the debug group information as a text string.

TODO: Document CreateGroup() and everything that comes after it in Groups.zsc.