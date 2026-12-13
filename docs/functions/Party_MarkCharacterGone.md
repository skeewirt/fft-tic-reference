# Party_MarkCharacterGone

- **Address:** `0x1402C5178`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Party_MarkCharacterGone(const uint8_t *unit, int value)`
- **Callers:** Battle_InitScene, AfterBattle_ListLeavingUnits, AfterBattle_StoreUnits
- **Callees:** Party_WriteCharacterStateVar

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the state variable of the character a unit is (Party_WriteCharacterStateVar) to the given value when the unit leaves; for the two bytes 15 and 72 only when no other save record still holds either.

## Behavior

- V: a unit whose character byte is neither 15 nor 72 goes straight to Party_WriteCharacterStateVar(byte, value).
- V: for byte 15 or 72 it counts the live save records other than the unit's own (its byte +2 names it) whose byte +0 is 15 or 72; a record counts only when no entry of the after-battle list (dword_14376CD40, count dword_14376CC68) names a battle unit with that same save record and byte. The variable is written only when nothing was counted.
- V (read in the callers' code): the values passed by the callers: 12 from Battle_InitScene (the join screen's Refuse), 13 and 14 from AfterBattle_ListLeavingUnits (low Brave, high Faith), 15 from AfterBattle_StoreUnits (a unit lost in the battle).

## State touched

- Calls: [Party_WriteCharacterStateVar](Party_WriteCharacterStateVar.md)
- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md), [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [AfterBattle_ListLeavingUnits](AfterBattle_ListLeavingUnits.md)
- Observed behaviours: [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md)

## Notes

The name is ours (the database label was sub_1402C5178).

## Open questions

None recorded.
