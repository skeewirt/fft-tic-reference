# MusicSlot_FetchRecord

- **Address:** `0x1402B1F08`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 MusicSlot_FetchRecord(int slot)`
- **Callers:** EventCmd_ActivateSlotParam and about 18 more event and menu functions
- **Callees:** sub_1402B1ED0 (reset)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Activates an event sound slot: loads its sound id and the three record dwords into the music state.

## Behavior

- V: clears the music state (resets it from a default block); a slot of 0 returns 0.
- V: stores slot - 1 as the active slot, loads the sound id of the slot into the music state and copies the three dwords of the sound's record (MusicSlotRecords, stride 12) into words 1..3.
- V: when the slot has an object, remembers it as the current slot object and returns it.
- V: the three row dwords are loaded into dwords 1..3 of the pending state at xmmword_140D3A900 (dword 0 is the track); sub_1402BAB78 copies dwords 1..3 into xmmword_140D3A8E0, and no code reads them from there (the only references to that block's dwords 1 and 2 are the four stores), so the second and third row dwords (value_a, value_b) have no effect.
- V: OpeningTask_7 contains the same fetch inline (reads at 0x14033299D, 0x1403329A5 as one qword for +4..+11, and 0x1403329B3).
- I: stock values of the second and third dwords are arbitrary-looking numbers (row 1 = 139200 / 4071360), consistent with leftover data.
- V: when the slot has an object it stores the slot in dword_1418623A0 and the sound id in dword_1418623B8 (0x1402B1F75..0x1402B1F9A); a music transition saves these two globals into its node and later restores them.
- I: sound id 127, the one a finished hold countdown loads into slot 1, is not named anywhere in the executable.

## Referenced by

- Called by: [OpeningTask_7](OpeningTask_7.md), [SoundManager_Update](SoundManager_Update.md), [Tavern_Leave](Tavern_Leave.md), [sub_1401D9174](sub_1401D9174.md), [sub_14033FE00](sub_14033FE00.md)
- Observed behaviours: [EventSoundGroupAndMusicSlotOperandWidths](../behaviors/EventSoundGroupAndMusicSlotOperandWidths.md), [MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath](../behaviors/MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath.md), [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md)

## Notes

Name is ours.

## Open questions

?: what the two record numbers do in the music loader.
