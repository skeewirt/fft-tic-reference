# Unit_FindByCharacter

- **Address:** `0x140272538`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int Unit_FindByCharacter(int character)`
- **Callers:** BattleEventCond_Eval, BattleEventCond_FindUnit
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a unit by its character number (byte +0 of a unit record) among the battle units, then the absent ones, then the save records, and tells where it is by the return value.

## Behavior

- V: for character <= 127 or 162 / 163: the index 0..20 of the present unit (+1 != 0xFF) whose byte +0 equals it; -3 when that unit has status bit +97 & 0x40 or +98 & 1.
- V: otherwise among the absent records (+1 == 0xFF) with +0 == character: -2 when +437 == 0, -3 when +437 == 0x80.
- V: otherwise -4 when a save record (g_UnitSaveData, 54 x 600) has byte +0 == character; else -5.
- V: a character above 127 (other than 162 / 163) -> -1.

## Referenced by

- Called by: [BattleEventCond_Eval](BattleEventCond_Eval.md), [BattleEventCond_FindUnit](BattleEventCond_FindUnit.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md)
- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [CharacterNumbersAboveTheGenericOnes](../behaviors/CharacterNumbersAboveTheGenericOnes.md), [EventScriptsNameUnitsByARecordByte](../behaviors/EventScriptsNameUnitsByARecordByte.md), [SceneScriptsNameStoryCharactersByCharacterByte](../behaviors/SceneScriptsNameStoryCharactersByCharacterByte.md), [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

The status bits (0x40 at +97, 1 at +98) and the 0xFF presence byte are tested through register masks, not as immediates in the listing. Reads g_PreviewUnitTable and g_UnitSaveData. The battle condition opcodes 33 and 34 test the return value (33: >= 0 or -4; 34: >= 0).

## Open questions

None recorded.
