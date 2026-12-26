> [!NOTE]
> You are expected to have some basic understanding of how behaviors work already. Such as that you need a BehaviorIterator to find subclasses of a behavior. i.e if you want to find ANY KAI_Behavior, you can't use FindBehavior(), otherwise it'll only return a result if the base KAI_Behavior class itself is attached on the calling actor.

UZDoom supports [[behaviors|https://zdoom.org/wiki/Classes:Behavior]], which can be used to attach logic to actors independent of the actor itself, somewhat like what inventory items are sometimes use to do. Something like a sparkling visual effect could be made into a behavior that causes _any_ actor its attached to, to produced sparkles around its hitbox.

# KAI behaviors
KAI has its own set of custom built-in behaviors that allow any actor (unless otherwise specified) to have access to certain features and effects. These behaviors all inherit from the base [[KAI_Behavior]] class.

KAI currently has the following behaviors:

## [[KAI_HeadlightSystem]]
An actor-agnostic behavior that adds vehicle-like headlights to any actor, these headlights can then move and rotate around relative to the actor, and the behavior can be used to control them. You can create both your own custom KAI_HeadlightSystem and [[KAI_Headlight]] to further customize it.

It is especially useful, as you can probably imagine, for giving [[vehicles|KAI_BaseVehicle]] headlights, but can also be used on any other actor. Such as for giving KAI_Humanoids flashlights, or making an addon that uses KAI to give non-KAI actors working headlights (such as to the enemies from [[Rampancy|https://forum.zdoom.org/viewtopic.php?f=43&t=67193]]).

## [[KAI_TargetForgetTimer]]
A simple timer which resets when the owner sees or hears their current target, once it reaches zero, [[A_ClearTarget|https://zdoom.org/wiki/A_ClearTarget]] is called and they lose track of it. This one can pretty much be set and configured on any actor from any mod.