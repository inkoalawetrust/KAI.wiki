# KAI_MixinActor

This class is a normal actor, however, it also has the [[KAI_CheckFunctions]] and [[KAI_UniversalFunctions]] [[mixins|https://zdoom.org/wiki/ZScript_mixins]] included.

This class exists because mixins can't be included in a class that is in a different mod. Which means that if, for example, you want to use _KAI_CheckFunctions_ in a non _[[KAI_Actor]]_ class of yours. Then this:
```php
Class MyCustomActor : Actor
{
	Mixin KAI_CheckFunctions;
	//Other code goes here.
}
```
Will create a startup error.

So to use the KAI library's' mixins. You must instead inherit from _KAI_MixinActor_:
```php
Class MyCustomActor : KAI_MixinActor
{
	//Other code goes here.
}
```