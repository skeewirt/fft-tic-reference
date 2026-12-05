# SeDefineLinkTypes

- **Kind:** registry
- **Area:** [Event system](../areas/event-system.md)
- **Resolved by:** [sub_1400F4BCC](../functions/sub_1400F4BCC.md), [sub_1400F4C54](../functions/sub_1400F4C54.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The link type words of a SeDefine row (the user-interface sound table) and what the play and stop routines do with the linked id. The row's +0x8 is the type, the id follows.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="soundcue"></a>102 | `SoundCue` |  | V | Plays the cue id - 1 (SoundCue_Play) or stops it (sub_1402B20E4). |
| <a id="soundenhanced"></a>350 | `SoundEnhanced` |  | V | A SoundEnhanced row: started with EventSoundEntry_Append, stopped with EventSoundEntry_SetStateById. |
| <a id="jingle"></a>382 | `Jingle` |  | V | A Jingle row: Jingle_Play / Jingle_Stop. |
| <a id="soundevent"></a>384 | `SoundEvent` |  | V | Starts and stops by the sound manager's routines sub_1401D80A8 / sub_1401D80EC with (manager, 10, id + 1). |

## Behavior

- V: for any other type the row pointer is left in the return register (no sound).

## Notes

Names of the types are ours; the numbers are the words the routines compare.

## Open questions

? what 0x180 stands for in the game's data (the numbers 0x66, 0x15E, 0x17E, 0x180 look like row-kind ids of other tables).
