KAI NPCs can be made to follow certain orders that can change their behavior, including being able to be given said orders by specific actors. Such as being ordered to follow the actor that commanded them to do so. Like other features such as [[hazards|Hazard system]] and [[NPC groups]], the order system is kind of a blank slate on its' own for the most part. It can however be made to also work in conjunction with the latter, such as only accepting orders from other group members.

## Order types
A list of all the built-in orders and the CurrentOrder variable that stores the currently followed order can be found [[here|KAI_Actor#currentorder]]

## Functions
The primary and only real normal function of the order system is SetNPCOrder(), which is how the current order of an NPC can be changed properly. Alongside with its' ACS counterpart, both can be found [[here|AI-functions#order-functions]]. The order system also uses the [[OnOrderChange()|Virtual-functions#onorderchange]] and [[AfterOrderChange|Virtual-functions#afterorderchange]] virtual functions, which can extend or modify the behavior of SetNPCOrder() like [[OnWander()|Virtual-functions#onwander]] does for [[KAI_Wander()]]

# See also
- [[HandleFollowingActor()|Virtual-functions#handlefollowingactor]]
- [[ActorFollowDist|KAI_Actor#actorfollowdist]]
- [[NPC groups]]