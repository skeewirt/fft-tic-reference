# JobChange_PreviewScreenStep

- **Address:** `0x140369AB0`
- **Area:** [Job list and unlock](../areas/job-list.md)
- **Prototype:** `void JobChange_PreviewScreenStep(...)`
- **Callers:** sub_1402BC720
- **Callees:** EventVar_Write, EventVar_Read, JobScreen_ShowPopup, EventTask_Start, EventThread_Yield, EventTask_WaitFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of the change-job preview screen's controller: sets up the preview state for the selected party unit and, at a certain phase, walks the ability-event pair list to set story event variables for matching units.

## Behavior

- V: when the phase word word_141D3B510 is non-zero and its low byte is 16 or less, it only counts the word up and returns.
- V: past the wait it reads the preview node's state value: 1000 (after setting that state again through CharaMenu_RequestState) and 1100 go on to the pair walk, 1107 sets that state and returns, any other value returns.
- V: it then walks tbl_AbilityEventPairs (15 four-byte entries, each a key word and an event variable word, ended by a key of -1, all bits set): for every entry whose key equals byte +114 of the selected party unit (g_PartyUnits[g_SelectedUnitIndex]) it writes the entry's variable with the value 12 (EventVar_Write).
- V: when the selected unit's byte +114 is 15 or 72 and at least two party units have byte +114 equal to 15 or 72, that write is skipped and the walk ends.
- V: with the phase word zero it instead starts the preview for the selected unit: it records a state byte (byte_143D1B058: 2 when unit byte +359 is non-zero, 3 when bit 2 of unit byte +112 is set, otherwise 1 or 0 by a test on the marker byte and the unit word +44 being below 50; 100 while the preview runs), derives a start code from the marker byte (a value from the job id plus 23 or plus 97 by that state, or a random 0..7 with 8 or 16 added for units outside the job range) and starts the preview task with 59392 added to it.
- I: the start code names an animation or text row of the preview; its table was not read.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [EventVar_Read](EventVar_Read.md), [JobScreen_ShowPopup](JobScreen_ShowPopup.md), [EventTask_Start](EventTask_Start.md), [EventThread_Yield](EventThread_Yield.md), [EventTask_WaitFrame](EventTask_WaitFrame.md)
- Reads: [tbl_AbilityEventPairs](../globals/tbl_AbilityEventPairs.md)

## Referenced by

- Observed behaviours: [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md), [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md)
- Reads tables: [AbilityEventPairs](../tables/AbilityEventPairs.md)

## Notes

Read in the decompilation; only the pair walk and the state byte were followed through. The name is ours (the database label is sub_140369AB0). Byte +114 of the party unit is the look marker the portrait lookup also reads (PartyUnit_GetFaceRecord).

## Open questions

? what event variables the stock pairs name and what the value 12 means; ? the meaning of the preview state values 1000, 1100 and 1107.
