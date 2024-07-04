The KAI library has hundreds of functions for making intelligent NPCs with. The majority of which are inside of [[KAI_Actor]].

This page serves as a disambiguation/overview list for all pages on the wiki that cover functions.

## ACS interface
These are functions that can be called from ACS to perform library actions like creating an [[NPC group|NPC groups]] or fetching info from [[KAI_DataToken]] for non-KAI mods with optional support for the library.
- [[ACS interface]]

## Base NPC functions
These are lists of functions shared by all NPCs, and are part of [[KAI_Actor]]. Separated by type:
- [[Virtual functions]]
- [[AI functions]]
- [[Movement functions]]
- [[Chase functions]]
- [[Check functions|KAI_CheckFunctions]]
- [[Misc and utility functions]]

## Land vehicle functions
These are virtual and non-virtual functions shared by all vehicle NPCs. Which is currently the only NPC type implemented in the library.
- [[Vehicle functions]]
- [[Turret functions]]

## Creature functions
These are functions shared by all [[creature|KAI_Creature]] NPCs.
- (TBD)
## Humanoid functions
These are functions shared by all [[humanoid|KAI_Humanoid]] NPCs. Humanoid NPCs being non-vehicle NPCs that are generally smarter than normal non-vehicle (creature) NPCs.
- [[KAI_Humanoid]]
## Shared functions
These are functions shared by vehicle and humanoid NPCs through a shared mixin.
- [[Shared functions]]