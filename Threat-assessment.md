NPCs based on the KAI library have access to a threat level assessment system. Which allows them to determine how dangerous another actor is, so that they can inform their behavior around it.
Actors can give themselves preset threat levels, but if they don't. Then the NPC checking them will try to figure out on its' own how dangerous the other actor is based on factors like how much health it has, if it can fly, if it moves fast, [[can reflect projectiles|https://zdoom.org/wiki/Actor_flags#REFLECTIVE]], etcetera.

[[A list of all available threat levels can be found here.|https://github.com/inkoalawetrust/KAI/wiki/AssessThreatLevel()#threat-levels]]

## How it works
The threat level system is handled by the [[AssessThreatLevel()]] virtual function, which returns a threat level ranging from _THREAT_NONE_ to _THREAT_UNSTOPPABLE_.

Moreover, KAI NPCs have a ThreatLevel property (TODO: Add link to that property on the KAI_Actor page) which can assign them a preset threat level. Actors not based on KAI_Actor can also have threat levels pre-assigned to them by using the [[KAI_DataToken]] item, and setting its' _ThreatLevel_ variable to the threat level you want the non-KAI NPC to have. Threat levels can also be dynamically changed by the actor, such as when it does certain attacks.

In addition, KAI NPCs have a ThreatLevelThreshold property (TODO: Add link here too), which can be used to specify a particular threshold, above which the NPCs does a certain action, such as changing up its' attacks, or beginning to run away.

#### See also
- [[ThreatLevel|https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor#threatlevel]]
- [[ThreatLevelThreshold|https://github.com/inkoalawetrust/KAI/wiki/KAI_Actor#threatlevelthreshold]]
- [[AssessThreatLevel()]]