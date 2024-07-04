One of the non-gameplay features of the KAI library is interacting with multiple mods that use its' code for their NPCs, and being able to make mods that don't use the library whatsoever be able to maintain partial support without requiring the library as a dependency, below is a list of a few of the ways that the library can and/or is supposed to maintain mod interoperability:

## Interoperability between different KAI-based mods
The KAI library can be used like any other mod (Since it is one), which means that you can base your mod on the stock version of the library, which will guarantee that it will be able to interact and support other mods that also use the stock version. That is what I myself (inkoalawetrust) are doing with my own mods that use the library, to maintain compatibility between each other. Ideally by packing the library into a .pk3 archive called `KAI.pk3`

However, if you want to make your own custom version the library, and/or merge it on your project, like how most GZDoom libraries are used, then you can also do that, though keep in mind that being able to work with other KAI-based NPCs, and resolving class and function name conflicts with the stock library, or other mods that use their own forks of it is up to you in that case.
<!--Unlike most GZDoom libraries, KAI is not normally meant to simply be merged a existing project, which would then require having to rename a ton of methods and classes for your mod, to ensure it doesn't break when another mod that uses the library is loaded alongside it. And keeps mods in their own little microcosms (Barring large mods with mods of their own, like Complex Doom, Brutal Doom, Hideous Destructor, etc).

Instead, the KAI library is meant to simply be loaded as another mod in the load order. That way, there is a single consistent codebase that multiple mods can share with each other, removing the hussle of having to manually comb through and rename half the codebase, and allowing for the NPCs from totally different mods to be able to interact with each other (e.g through their [[threat levels|Threat assessment]], hazard zones (TBD) etc).

![](https://cdn.discordapp.com/attachments/762804188807168010/1094310075507691582/Library_Usage.png)

This is not too dissimilar from how GMod's [VJ Base](https://github.com/DrVrej/VJ-Base) addon functions, which is what this library is partially inspired by. Besides being a common codebase for all of my own mods to be able to use.
### Exceptions
There is an exception to every rule, and this case is no different. While I heavily recommend using the library like described above, instead of merging it like is standard for GZDoom libraries. That doesn't mean that you can't just merge it anyway, of course. The above guidelines are largely for gameplay mods and mapsets, like a monster pack and a 10 map mapset that both happen to use the library.
There are certainly cases where it would make more sense to merge the library like:
- **Making a standalone game or total conversion:** If you are using this library to make a TC or full game, then it would obviously make sense to just merge the library, it's not like the game will work with any vanilla Doom mods to begin with.
- **Using it as part of a large mod/certain mods:** Another reason that merging the library into your mod would make sense would be if it is going to be part of a large mod or full mapset or the likes. For example, if Hideous Destructor were to use this library (Lol I wish), it would make sense to just merge it directly into the mod, to also make your own changes and additions to the library itself.
- **Just felt like it:** At the end of the day, using the library as an external mod with a common set of classes, methods, etc is just a suggestion. It's not set in stone and I can't exactly send Delta Force after you if you ignore it or something.-->

## KAI support for non-KAI mods
Besides being usable as a dependency for other KAI mods. Mods not made with the KAI library can also add optional, partial support for the library through the [[KAI_DataToken]] item, which can be used to add certain types of KAI data to non-KAI actors. All without your non-KAI mod being unable to run due to missing classes or methods if the library isn't loaded alongside it.

[[For more information, check out this guide.|Adding support for KAI NPCs to your non-KAI mod]]

## Compatibility patches for non-KAI mods
Continuing from above, another way of adding KAI support to a non-KAI mod could be through an external patch, as opposed to first party optional support on the mod itself. For example, making an [[event handler|https://zdoom.org/wiki/Events_and_handlers]] that checks a hardcoded list of class names from that mod as they spawn, and gives the matching ones data tokens with hardcoded values in them. Like giving every instance of a custom Cyberdemon in this hypothetical mod a data token with a threat level of THREAT_VERYDANGEROUS.

#### See also
- [[Adding support for KAI NPCs to your non-KAI mod]]
- [[ACS interface]]
- [[KAI_DataToken]]