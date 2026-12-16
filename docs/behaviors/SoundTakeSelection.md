# SoundTakeSelection

- **Kind:** observed behaviour
- **Scope:** the six Sound classes of the SEAD driver and the takes of one Sound
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SoundBankSab](../formats/SoundBankSab.md), [Sound_CreateFromBank](../functions/Sound_CreateFromBank.md), [RandomSound_SelectTakes](../functions/RandomSound_SelectTakes.md), [SoundBase_LoadSequences](../functions/SoundBase_LoadSequences.md), [SoundBase_AddSequence](../functions/SoundBase_AddSequence.md), [UnitVoice_Request](../functions/UnitVoice_Request.md), [BattleVoice_SetPattern](../functions/BattleVoice_SetPattern.md), [FacilityVoice_PickLine](../functions/FacilityVoice_PickLine.md), [SoundCue_Play](../functions/SoundCue_Play.md), [EventSound_SetStateParameter](../functions/EventSound_SetStateParameter.md), [BattleSound_SetStateParameter](../functions/BattleSound_SetStateParameter.md), [NxdDataSeadStateParameter](../tables/NxdDataSeadStateParameter.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A Sound can hold several takes. Its kind (header +4) decides which of them play: all of them, one at random by weight, one after the other, one on a timer, or the ones made for the current scene. Every stock voice cue with several takes is the random kind, with one exception.

## Behavior

- V (code): the bytes +0x10 and +0x11 of a take's Sequence header are its weight and its group. Consecutive takes with the same group number are one group: they are chosen and played together. A group's weight is the weight of its first take.
- V (code): kind 1, Sound: every take plays.
- V (code): kind 2, RandomSound: every group of weight 0 plays, plus one weighted group. The game rolls 0 to 100, both included, adds the weights up in order and takes the first group whose running total reaches the roll. With weights that add up to 100 each group has its weight in 101 chances, the first one more.
- V (code): kind 2 does not play the same group twice in a row: when the roll gives the previous group, the heaviest other group plays instead (the first one on a tie). Flag 0x20 of Sound +0x19 turns this off. The last choice is kept in the loaded header at +1 (0xFF in the file: none yet).
- V (code): kind 3, OrderSound: every weighted group plays, plus one group of weight 0, the next one in order at each start; +1 holds the position and wraps.
- V (code): kind 4, CycleSound: every group of weight 0 plays, plus one weighted group chosen as in kind 2. A timer then adds another weighted group, again and again. Its time is drawn between header +0x10 and +0x14 (milliseconds), and header +0x18 is the most weighted groups that play at once.
- V (code): kind 5, SwitchSound: the takes whose window holds the selector play (start <= selector < end; the window is the two f32 at Sequence +0x10 and +0x14, so this kind has no weights). The selector is the value of the driver parameter the Sound names; with the name default, or with no name, it is the number the game sends with the start, and for the name distance it is the distance.
- V (code, data): the 104 stock sounds of kind 5 are how the Enhanced version gives one sound effect a different take in different scenes. 82 of them name enhanced_event_state and 22 name enhanced_battle_state.
- V (code): enhanced_event_state is 0 outside story events. While an event runs it is the state_value of the SeadStateParameter row the event's EventId row names, and 1 when the event has no row. 850 of the 887 rows give 1; the others give 0 (2 rows) or 2 to 11. SoundManager_Update sets it through EventSound_SetStateParameter.
- V (code): enhanced_battle_state is 1 during a battle and 0 otherwise (BattleSound_SetStateParameter, keys 21 and 20).
- V (data): most of them have two takes, one for state 0 and one for every other state (54 sounds for the event state, 22 for the battle state). Others single out some events: state 7 and up, 10 and 11, or 11 alone; sound 119 has a take of its own for each of the states 0 to 6.
- V (code): in a bank, kind 0 and kinds above 5 create nothing. The sixth class, VariationSound, is made only for a bank that is not a .sab; it keeps the requested sound index (+1560 of the object).
- V (data): stock kinds: 1 for the single sounds, 5 for 104 sounds of sound.sab, 2 for the voice cues with several takes. Kinds 3 and 4 are not used.
- V (data): the 171 multi-cue voice banks hold 2,344 cues of kind 2 with several takes (one language counted), and their weights always add up to 100: 50/50 (675 cues), 33/33/34 (1,125), four times 25 (457), five times 20 (84), ten times 10 (3). The exception is cue 20 of bank bs006: kind 1 with two takes, so both play.

## Open questions

? why some single-take cues are kind 1 in one language and kind 2 in the other (both play the one take).
