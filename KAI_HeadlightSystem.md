Parent class: [[KAI_Behavior]]

## Description
A handler for attaching [[headlights|KAI_Headlight]] to actors, particularly [[vehicles|KAI_BaseVehicle]], though it can also work on non-vehicle classes. This behavior handles tracking the spawned custom headlights and controlling them.

By default the headlights will be turned on and off based on if the sector the owner is currently on falls below a specified threshold. But this can be disabled to allow you to turn them on and off exactly how you want to.

The class can also be inherited from to create custom versions, such as a headlight system that flickers random lights when the actor falls below their WoundHealth property.

TBD: Add a new image of the headlights, and maybe also keep the old Army Car video too.

A headlight system can be added to an actor like this:
```PHP
	Override Void PostBeginPlay() //Can be done anywhere, but presumably you want it to *spawn* with the headlights and use them as needed.
	{
		Super.PostBeginPlay();
		
		Let Lights = KAI_HeadlightSystem(AddBehavior ('KAI_HeadlightSystem')); //Give the actor the headlight system.
		If (Lights)
		{
			Lights.MinLightLevel = 88; //Change this value away from its default value, the default of 104 is too high or something.
			//Add headlights to the behavior owner (this actor).
			Lights.AddHeadlight ((32,16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
			Lights.AddHeadlight ((32,-16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
			Lights.AddHeadlight ((20,16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT|Lights.HSF_BACKLIGHT,(255,0,0),128,(20,40));
			Lights.AddHeadlight ((20,-16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT|Lights.HSF_BACKLIGHT,(255,0,0),128,(20,40));
		}
	}

```
### Turning the headlights off on actor death
By default, the HEADLIGHTS_DISABLEONDEATH flag does nothing on its own, leaving its implementation to the modder. Here's three ways this could be done:
#### Die() override
This is the simplest and most performant method, and the best one overall. If you are adding headlights to a custom actor that you control the code of, then simply override its' Die() method to disable the headlight system, like this:
```PHP
	Override Void Die (Actor Source, Actor Inflictor, Int DmgFlags, Name MeansOfDeath)
	{
		Super.Die (Source, Inflictor, DmgFlags, MeansOfDeath);
		
		//NOTE: Keep in mind that FindBehavior can't find child classes like custom headlight systems
		//So for finding ANY headlight system, use a BehaviorIterator to search the actors' behaviors instead.
		Let Lights = KAI_HeadlightSystem(FindBehavior('KAI_HeadlightSystem'));
		If (Lights && Lights.Flags & Lights.HEADLIGHTS_DISABLEONDEATH)
		{
			Lights.TurnHeadlightsOff();
			Lights.LightMode = Lights.HEADLIGHTS_DISABLED;
		}
	}
```
Turning them back on after resurrection is trickier, because there's no actor virtual like there is for dying. But could be handled by overriding your actors' Raise: state.
Or by searching in an event handler with WorldThingRevived() if an actor has the headlight system (or any variant) with DISABLEONDEATH enabled, and reenabling the headlights from there. Less performant (at minimum you'd be calling FindBehavior() or a behavior iterator every time something is revived), but more elegant code wise, unless a Resurrected() virtual method is added to actors one day.
#### Event handlers
Using an event handler is less performant but very ideal (or necessary) for actors you don't have control off (or don't want to make replacements for). You could for example use it to make an addon for a non-KAI mod, that adds headlights to specific non-KAI NPCs, then disables and reenables them. By simply checking WorldThingSpawned/Died/Revived() for if the actor affected is the non-KAI NPC you want, like this:
```php
Class CoolAddonHandler : EventHandler
{
	Override Void WorldThingSpawned(WorldEvent E)
	{
		If (E.Thing && E.Thing Is 'NonKAIHeretic') //Give this heretic the light of KAI.
		{
			Let Lights = KAI_HeadlightSystem(E.Thing.AddBehavior ('KAI_HeadlightSystem'));
			If (Lights)
			{
				Lights.MinLightLevel = 88; //Change this value away from its default value, the default of 104 is too high or something.
				//Light him up.
				Lights.AddHeadlight ((32,16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
				Lights.AddHeadlight ((32,-16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
			}
		}
	}
	
	Override Void WorldThingDied (WorldEvent E)
	{
		If (E.Thing && E.Thing Is 'NonKAIHeretic') //Heretic vanquised, handle turning his lights off for him because he is stupid (he doesn't run on KAI).
		{
			Let Lights = KAI_HeadlightSystem(E.Thing.FindBehavior('KAI_HeadlightSystem'));
			If (Lights && Lights.Flags & Lights.HEADLIGHTS_DISABLEONDEATH)
			{
				Lights.TurnHeadlightsOff();
				Lights.LightMode = Lights.HEADLIGHTS_DISABLED; //Just in case something else tries turning the lights on again.
			}
		}
	}
	
	Override Void WorldThingRevived (WorldEvent E)
	{
		If (E.Thing && E.Thing Is 'NonKAIHeretic') //Heretic returned. Bring the light back to his eyes.
		{
			Let Lights = KAI_HeadlightSystem(E.Thing.FindBehavior('KAI_HeadlightSystem'));
			If (Lights && Lights.LightMode != Lights.HEADLIGHTS_ON) //Lights not already on for some reason.
			{
				Lights.LightMode = Lights.HEADLIGHTS_OFF; //Set headlights to just being normally off.
				Lights.TurnHeadlightsOn();
			}
		}
	}
}
```
Something like the above example code should allow an actor that has no clue what KAI is to have headlights attached to them, enabled and disabled based on sector light level (or your own custom conditions, if it's your custom headlight system instead!). And to then have the headlights turn on and off based on if they just died or live.
#### Custom headlight system that checks the owners' pulse
This one is also relatively simple, but also the most expensive as it'd run every tick. But you could also simply make and use a custom headlight system instead, which overrides the originals' Tick() to add an additional check for HEADLIGHTS_DISABLEONDEATH.

This is also a fairly universal way to do it (i.e just handing it to non-KAI actors on WorldThingSpawned() and letting it do the rest), but again, could cause performance penalties. Plus, if you have to give it through an event handler that only fires when something actually happens, AND you can't modify the actors' code, well, why not just use the event handler method instead?

## Variables
#### Headlights
**Type:** [[KAI_Headlight]] array

The array that stores every headlight that the behavior instance manages.
#### LightClass
**Type:** [[KAI_Headlight]] class

The headlight class that AddHeadlight() should create. Has to be a child of _KAI_Headlight_. Can be useful for custom headlights, such as headlights that point at something. The default is _KAI_Headlight_
#### Flags
**Type:** HeadlightFlags enum

The flags that apply to this behavior.

- HEADLIGHTS_DISABLEONDEATH: The headlight behavior should be set to HEADLIGHTS_DISABLED when the behavior owner dies. This is just a hint and does nothing on its own. It's up to you to do this, such as by overriding your custom actors' Die() virtual to find and disable the behavior (if the behavior is flagged to work like that).
#### LightMode
**Type:** HeadlightModes enum

The current state of the headlights.
> [!CAUTION]
> Turning the headlights on or off should be handled with TurnHeadlightsOn/Off(). Just changing the _LightMode_ will not work.

- HEADLIGHTS_OFF, HEADLIGHTS_ON: Self explanatory. Headlights are off by default however.
- HEADLIGHTS_DISABLED: The headlight system is disabled, preventing TurnHeadlightsOn() from execution. This value you CAN manually set, however you need to call TurnHeadlightsOff() separately.

#### MinLightLevel
**Type:** Integer

The minimum light level that the Owners' CurSector can be. If the sector is at or below this light level, the headlights will be automatically enabled. Setting this to -1 will disable this behavior entirely, allowing you to fully control the headlights on your own terms. Default is 104.

#### AddedLightLevel
**Type:** Integer

The light level to increment the Owner's native LightLevel property by when the headlights are on. Default is 64.
> [!NOTE]
> [[The default actor light level is -1|https://zdoom.org/wiki/Actor_properties#LightLevel]], so adding 64 to it actually results int a light level of 63.
>
> Also, by default light levels are absolute, so this default will actually make the actor (and any sprites it has if its a KAI vehicle) very dark by default. Instead you should give your actor (and any turrets) the +ADDLIGHTLEVEL flag, or change this value to an absolute value like 140.

#### OnSound, OffSound
**Type:** Sound

The on and off sounds that the behavior plays on its Owner when the headlights are turned on or off, respectively.
## Virtual functions
### OnHeadlightsEnabled()
#### Function:
Called when the headlights are turned on by TurnHeadlightsOn(). The _OnSound_ and _AddedLightLevel_ that affect the owner (and any vehicle turrets) are executed from here.
### OnHeadlightsDisabled()
#### Function:
Called when the headlights are turned off by TurnHeadlightsOff(). The _OffSound_ and subtracting the behaviors' _AddedLightLevel_ (including on any vehicle turrets) are executed from here.

## Functions
### AddHeadlight()
#### Parameters:
- Offsets: The Vector3 offsets of the headlight relative to the owner. Keep in mind that HSF_BACKLIGHT flips these to the back of the actor, so using a negative X coordinate like you would for Y (to have lights to the left and right side of a car for example) is unnecessary.
- Flags:
  - HSF_BACKLIGHT: Flip the facing angle and offsets of the light to behind the Owner, instead of in front of them.
  - HSF_SPRITEROT: The headlight takes into account its owners' SpriteRotation property.
  - HSF_CARDINALS: The [[headlight snaps its' angle to the nearest 8-direction cardinal angle|KAI_Math#GetNearestCardinalAngle]] instead of freely rotating. This allows the lights' angle to match with the sprites of its' owner. For example a KAI_Humanoid using the headlight system as a flashlight would have the lights' angle snap to where its sprites are facing.
  - HSF_16ANGLES: Ditto, but with 16 angles instead, for sprites with 16 angles.
- LightColor: The RGB value of the headlight, passed as a Vector3. Default is white, so (255,255,255).
- Intensity: How strong the light is. Default is 256.
- SpotlightAngles: The inner (X) and outer (Y) angle of the headlight. Default is (10,25), the default of the native DynamicLight class.
#### Return type(s):
- Returns the created KAI_Headlight instance.
#### Function:
Creates an instance of the KAI_Headlight actor with the specified parameters and adds it to the behaviors' _Headlights_ array.
### TurnHeadlightsOn()
#### Function:
Turns on the headlights attached to the behavior of the owner isn't dead or the headlight system is set to disabled. And calls the corresponding virtual event.
### TurnHeadlightsOff()
#### Function:
Turns off the headlights. And calls the corresponding virtual event.

## See also
- [[KAI_BaseVehicle]]