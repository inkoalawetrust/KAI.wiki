Parent class: [[KAI_Behavior]]

## Description
TBD

### Turning the headlights off on actor death
TBD: Write the three methods this can be done. Creating a custom headlight system, just adding Die() overrides to the actor (if it's a custom one) to turn it off. Or doing it through event handlers (which you'd do anyway if say you wanna give headlights to non-KAI actors).

## Variables
#### Headlights
**Type:** [[KAI_Headlight]]s array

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
- TBD: Parameters!
#### Return type(s):
- Returns the created KAI_Headlight instance.
#### Function:
Creates an instance of the KAI_Headlight actor with the specified parameters and adds it to the behaviors' _Headlights_ array.
#### Example:
An example of a vehicle NPC that initializes its headlights:
```php
	Override Void PostBeginPlay()
	{
		Super.PostBeginPlay();
		
		//snip
		
		If (!User_NoHeadlights)
		{
			Let Lights = KAI_HeadlightSystem(AddBehavior ('KAI_HeadlightSystem'));
			If (Lights)
			{
				Lights.AddHeadlight ((32,16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
				Lights.AddHeadlight ((32,-16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT,intensity:128);
				Lights.AddHeadlight ((20,16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT|Lights.HSF_BACKLIGHT,(255,0,0),128,(20,40));
				Lights.AddHeadlight ((20,-16,16),Lights.HSF_CARDINALS|Lights.HSF_SPRITEROT|Lights.HSF_BACKLIGHT,(255,0,0),128,(20,40));
			}
		}
	}
```
### TurnHeadlightsOn()
#### Function:
Turns on the headlights attached to the behavior of the owner isn't dead or the headlight system is set to disabled. And calls the corresponding virtual event.
### TurnHeadlightsOff()
#### Function:
Turns off the headlights. And calls the corresponding virtual event.

## See also
- [[KAI_BaseVehicle]]