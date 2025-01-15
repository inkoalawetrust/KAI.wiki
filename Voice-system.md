The voice pack system is a feature that allows for creating packs that constitute an NPC's "voice", using a custom lump/file format. These packs can then be accessed by NPCs to speak them to say the defined voice lines of the pack, segregated in different types of voices, such as voice lines for being scared of something, voice lines for joining a [[group|NPC groups]], etcetera.

This page is mainly concerned with the non-technical aspects of the voice system, mainly the KAI_VOICES file itself.

# KAI_VOICES
This is the special file that voice definitions are parsed and generated from. Each mod can only have ONE KAI_VOICES file, and ONLY in the root directory of the archive, you cannot make additional files like KAI_VOICES.Whatever (Only one file will be parsed out of the whole mod), nor does the format support #include directives. (Though these limitations might be removed in the future.)

## Syntax
Below is an example of the basic syntax of a Voice{} block, the primary, and currently only block which KAI_VOICES has.
```
Voice Example
{
	See = "Sight1", "Sight2"
	Custom NewType = "Custom1"
}
```

As seen here. _Voice_ marks the block as being a voice definition. _Example_ will be the name of the voice pack. _See_ is one of the built-in voice types (More info below). _Custom_ is used to mark what comes next on that line as a custom, arbitrary voice type on the pack, as opposed to any built-in one. Followed by _NewType_ which is the name of the custom voice type.

Both the _See_ and _NewType_ types are followed by an = sign, and then a list of comma separated strings in quote marks. These strings NEED to be SNDINFO-defined sounds for the voice type to store.

Here is a list of all the existing voice types supported by KAI_Voice:
- See: The NPC just saw the player and/or target and is cautiously optimistic.
- Fear:
TBD

# ZScript API
TBD

## Notes
- The actual ZScript voice data ([[KAI_Voice]]) is transient, meaning that it is not saved on game exit, and has to be reparsed every time, allowing voice packs to be modifiable between GZDoom sessions, such as for adding new sounds to a voice definition, or removing and replacing existing ones.