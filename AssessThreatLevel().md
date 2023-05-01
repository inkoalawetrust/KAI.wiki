## AssessThreatLevel (Actor _Other_[, Bool _CheckPlayers_ = True])
#### Parameters:
- Other: The actor whose threat level must be assessed.
- CheckPlayers: Should players be returned as THREAT_UNSTOPPABLE if they have buddha or god mode. Or be automatically returned as THREAT_DANGEROUS otherwise ? Default is true.

AssessThreatLevel() is the special virtual function in the KAI library that handles the [[threat assessment system|Threat assessment]]. It returns an enumerated threat level based on what conditions the _Other_ actor meets. The function can be overwritten to add entirely custom threat assessment logic, or to extend the existing logic.

Below are the threat levels included in the library, and roughly what vanilla monster they map out to:

| Threat Level | Value | Description |
| --- | --- | --- |
| THREAT_ASSESS | 0 | The default threat level. The virtual will heuristically determine what _Other_'s threat level is. |
| THREAT_NONE | 1 | The actor is harmless. e.g a prop or a defenseless enemy. |
| THREAT_VERYLOW | 2 | The actor poses minimal threat. e.g a mosquito enemy or something |
| THREAT_LOW | 3 | The actor poses little threat. e.g a Zombieman or Shotgunner |
| THREAT_MILD | 4 | The actor is somewhat dangerous. e.g a Chaingunner* or Imp |
| THREAT_NORMAL | 5 | The actor is an average threat. e.g a Pinky |
| THREAT_ABOVENORMAL | 6 | The actor is an above average threat. e.g a Hell Knight, Cacodemon, or Revenant |
| THREAT_DANGEROUS | 7 | The actor is dangerous. e.g a Baron of Hell, Arachnotron or Mancubus |
| THREAT_VERYDANGEROUS | 8 | The actor is a major threat. e.g bosses like Cyberdemons and Spider Masterminds |
| THREAT_SUPERDANGER | 9 | The actor is a GIGANTIC THREAT. Like, literally as strong as 5-6 Cyberdemons or more. |
| THREAT_UNSTOPPABLE | 666 | The actor is straight up unstoppable, like an NPC with NODAMAGE, or player with ultimate god mode. |

*Keep in mind that these heuristic threat levels are far from perfect, for example, Chaingunners are not merely THREAT_MILD, but GZDoom has no universal way to check how powerful a monsters' attack is.

### How it works
If the _Other_ actor is a KAI NPC that does not have a ThreatLevel specified (TODO: Add a link to the [[KAI_Actor]] subheading for that property), or it's a non-KAI NPC without a [[KAI_Token]] with a threat level specified, then the function will try to heuristically determine how threatening the actor is. This is largely done by checking how much health the actor has, and to a lesser extend based on if it can fly and/or move fast. As GZDoom has no way of universally figuring out how powerful an actors' attacks are.
For a more detailed breakdown, check the definition of the AssessThreatLevel() virtual in `/ZScript/Bases/Base.zsc`.

That being said, if the actor has a preset threat level specified, through the property or the KAI_Token variable. Then the function will simply spit out that threat level. Allowing you to define specific threat levels for NPCs.

### Checking players
In addition to assessing the threat level of NPCs. The function is also assesses the threat level of players. If _Other_ is a player with any of the god or buddha mode cheats enabled, they will be returned as _THREAT_UNSTOPPABLE_ like invulnerable NPCs are. But if not cheating, players will still be automatically returned as _THREAT_DANGEROUS_, since they are not mere NPCs, the only exception is if the players' username is _inkoalawetrust_, yes, I'm serious, you can check the source code.
None of these player checks will run if the _CheckPlayers_ parameter is set to false.

### Dynamic threat levels
Since the ThreatLevel property on KAI actors is simply an integer, you can change it dynamically to alter how dangerous other KAI NPCs perceive your actor as being. For example, you can make an Archvile with a normal threat level of _THREAT_DANGEROUS_, but also give it a secondary AOE resurrect attack, and while it is in its' AOE state, it will have its' threat level changed to _THREAT_VERYDANGEROUS_ until the end of that state sequence.

#### See also
- (TODO: Add a link to the ThreatLevelThreshold and ThreatLevel properties on the KAI_Actor properties section.)
- [[Threat assessment]]