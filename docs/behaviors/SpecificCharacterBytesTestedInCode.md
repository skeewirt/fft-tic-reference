# SpecificCharacterBytesTestedInCode

- **Kind:** observed behaviour
- **Scope:** engine (fixed character bytes)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [UnitWork_BuildForSlot](../functions/UnitWork_BuildForSlot.md), [Party_MarkCharacterGone](../functions/Party_MarkCharacterGone.md), [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md), [EventPreviewUnit_StageSlot](../functions/EventPreviewUnit_StageSlot.md), [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md), [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [Party_WriteCharacterStateVar](../functions/Party_WriteCharacterStateVar.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Besides the bands, the code tests a few character bytes by value: 15 and 72 (one character in two forms), 25, 30, 31, 42, 162 and 163.

## Behavior

- V: 15: UnitWork_BuildForSlot leaves a save record of byte 15 out of every party list while variable 759 is not 0; 15 and 72 share one state variable and are counted together before it is written.
- V: 72 has the dismiss lines of 73 and is skipped by a roster stepping mode when its job is hidden or it is down; 31 has a dismiss line of its own while variable 759 is set.
- V: 25 is taken by byte in event 281 (EventPreviewUnit_StageSlot); 42, 15, 31 and 30 are lent to guest records in the events 543, 552 and 570.
- V: 162 in event 518 (Battle_PlaceEntryUnits) gets the non-zero values of a seven-entry table written over its record from +26; 162 / 163 have their own portrait, face, shape, state variable and message lines.
- I: the +26 run of the battle record is the unit's equipment.

## Open questions

None recorded.
