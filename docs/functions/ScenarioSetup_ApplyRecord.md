# ScenarioSetup_ApplyRecord

- **Address:** `0x1402FB7C8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int ScenarioSetup_ApplyRecord(void)`
- **Callers:** sub_14020E578 (the scene entry; it turns refresh state 2 into 3 before the call, so every scene start rebuilds), sub_1402357C4, EventUnitBlock_RunTask (one event instruction)
- **Callees:** SceneVar_Read, SceneVar_Write, NxdRegistry_Find, NxdTable_GetRowById, NxdTable_GetEntryCount, NxdTable_GetLeafCount3, NxdTable_GetEntryByKeys3, NxdEntry_GetRow, SaveWork_UnpackToLive_Repair, EventChain_Find, sub_140257384, sub_140326080

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

At a scene start, applies the scenario setup record of the scene's event to the scene variables and rebuilds the per-event word table; in the mid-event refresh it only re-reads two scene bytes through the event's link.

## Behavior

- V: when the refresh state word (0x140D408F4) is 2 (set by one event instruction in EventUnitBlock_RunTask and by sub_1402357C4, each while scene variable 508 is 0, right before they call this function), it clears the scene bytes 0x140C6AD7A / 0x140C6AD76, reads g_BattleMapWords[var 39], and when the word is non-zero searches the records for the event number (w & 0xFF) + ((w >> 2) & 0x300) and copies that record's bytes +13 / +14 into them; nothing else is done (the table is not rebuilt).
- V: otherwise: clears scene variables 112..143, sets 509, moves var 39 on to the next event when variable 100 asks for it (with fixed jumps 90 -> 116, 298 -> 328, 740 / 742 -> 678), then rebuilds the words: for every record up to the first whose event number is 0 (bound 887, an immediate loaded into a register that also bounds the next search) it stores byte +18 + (byte +19 << 10), OR byte +20 << 8, at words[the record's event number].
- V: after the loop it writes words 401..404 and 400 as constants (400 and 404 depend on scene variable 510).
- V: then it searches the records for the scene's event (var 39, or the resume copy when the resume flag is 1); no record: variables 48 and 39 are set to 0 and it returns.
- V: with a record it reads the fields into scene variables: map byte +2 -> 51 (event 93 keeps 51), +3 nibbles -> 48 / 35, +4 -> 36, +7 or +15 -> 50, +9 / +11 -> 53 / 54 and their count -> 52, +17 -> 511, the two scene bytes +13 / +14, and collects the scene's characters from the EnhancedBattleEvent rows of the key at +22 (it returns before writing variable 51 when that key has no row, has 16 or more entries, or the list reaches 512 words).
- V: event numbers are read sign-extended from 16 bits in every search.
- V: byte +3 low nibble is the weather level (scene variable 35, 0..4) and the high nibble the map state (variable 48, 0..15); byte +4 is the night flag (variable 36). What they select: see the behaviours ScenarioWeatherLevelAndNightFlag and ScenarioMapStateIsOnlyAMapVariationSelector.
- V: bytes +5 and +6 are stored sign-extended in the scene words 0x140D407C4 / 0x140D407C8, the music tracks of music slots 1 and 2 (0 = none); Scene_StartMusic reads them and starts them through Music_StartSceneTracks.
- V: byte +13 is a portrait code (stored at 0x140C6AD7A) and byte +14 the event unit number that shows it (0x140C6AD76); the turn panel small-face code (sub_14022AA88) gives a unit whose +401 equals the second byte the first byte as face code, and the portrait cache builder sub_140300768 takes the code of its entry 54 from it.
- V: byte +15 replaces +7 as the unit entry number while scene variable 508 is set and dword_142FF9F4C is 0; the event viewer entry page (sub_1402D28C8) writes variable 508 = 1 for a replay.
- V: byte +17 is copied to variable 511 only when the area at +9 is non-zero: with 511 set the deployment grid pre-fills its first free cell with party member 0 and the commence check (DeploymentGrid_CommenceCheck) refuses a formation without member 0.
- V: byte +21 is read by neither ScenarioSetup_ApplyRecord nor Scenario_CheckBattleRecord, and no other code refers to the record block (whole-image operand census).
- V: each word of the character list collected from the EnhancedBattleEvent rows is the row's 16-bit condition opcode (column condition, row +4); a row whose value is 0 is skipped, any other value is appended to the word list at 0x140D3F550 as the trigger-condition opcode.
- V: for the key at scenario record +22: the entry count (keys[1]) must be below 16; for each entry k, word_140D40040[k] = 2 x (words so far); for each leaf row (keys[2]) whose opcode (row +4, i16) is not 0 it appends the opcode and then, by opcode (switch at 0x1402FBF5F / 0x1402FC0F1): opcode 1 = row +0xC (when non-zero), then values[0] when the array count (+0x18) is non-zero; opcodes 4, 11, 29, 33, 34, 35 = byte +8 of the CharaControlId row named by row +0x8 (nothing when +0x8 is 0); opcodes 5..8 = that byte (when +0x8 is non-zero), then values[0] when the count is non-zero; opcodes 24 and 37 = that byte (when non-zero), then values[0..2] when the count is exactly 3; opcodes 25 and 28 = row +0x10 when non-zero; 30 = row +0x1C when non-zero; 31 and 32 = row +0x20 when non-zero; any other opcode (22, 36, 38, 39 ...) = the opcode word only.
- V: it returns 0 when the word list reaches 512 words. Row fields +0x0, +0x6, +0xA, +0xE, +0x12, +0x1E and +0x24 are never read.
- V: a zero argument column is left out instead of being written as 0, so a chain loses its alignment with the argument-count table the scan steps by. Opcode 39 rows carry arguments the builder never copies, and the evaluator treats 39 as false.
- V: a non-zero CharaControlId key without a row makes the builder read byte 8 of a null pointer.
- V: bytes +5 (music) and +6 (music_2) are 1-based music ids stored in the scene words 0x140D407C4/C8 and consumed by Scene_StartMusic; 665 of the 887 rows carry music and 221 carry music_2. The 713 nonzero event ids (1..743) are unique; the 174 tail rows are zero.
- V: the word of an event says what follows it: bytes +18 and +19 (bits 0..1) are the next event's number, byte +20 what follows it: 0 the battle goes on, 0x80 the world map, 0x81 the next event's scene, 0x82 Game Over, 0x83 unused in the stock records. The mid-event refresh therefore reads bytes +13 / +14 of the next event's record.
- V: words 401 and 403 are 0, 402 is 0x8000; 400 and 404 are 0x8200, or 0x8000 while event variable 510 is set.
- V (2026-12-27): at the first scene setup of a new game (byte_1407829FA set; 0x1402FB9C9..0x1402FB9FA), when the dword at g_GlobalWork+0x80 is not -1 it loads that save slot into g_SaveWorkCurrent, calls SaveWork_UnpackToLive_Repair and writes -1 back: this is the carry-over of New Game+.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetLeafCount3](NxdTable_GetLeafCount3.md), [NxdTable_GetEntryByKeys3](NxdTable_GetEntryByKeys3.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [SaveWork_UnpackToLive_Repair](SaveWork_UnpackToLive_Repair.md), [EventChain_Find](EventChain_Find.md)
- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md)
- Writes: [g_BattleTriggerWords](../globals/g_BattleTriggerWords.md), [g_BattleTriggerChainStarts](../globals/g_BattleTriggerChainStarts.md)

## Referenced by

- Appears in flows: [BattleTriggerConditionsFromRowsToScan](../flows/BattleTriggerConditionsFromRowsToScan.md), [WorldMapStoryEventFlow](../flows/WorldMapStoryEventFlow.md)
- Observed behaviours: [DeploymentRowsOfEachBattle](../behaviors/DeploymentRowsOfEachBattle.md), [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md), [EventUnitFaceOfAScenarioRecord](../behaviors/EventUnitFaceOfAScenarioRecord.md), [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md), [MusicTrackIndex](../behaviors/MusicTrackIndex.md), [PlayerDeploymentAreaTableHasSevenHundredSixtyEightRows](../behaviors/PlayerDeploymentAreaTableHasSevenHundredSixtyEightRows.md), [ScenarioMapStateIsOnlyAMapVariationSelector](../behaviors/ScenarioMapStateIsOnlyAMapVariationSelector.md), [ScenarioRamzaRequiredRule](../behaviors/ScenarioRamzaRequiredRule.md), [ScenarioSetupRecordFeedsTheBattleSceneVariables](../behaviors/ScenarioSetupRecordFeedsTheBattleSceneVariables.md), [ScenarioSetupRowReaders](../behaviors/ScenarioSetupRowReaders.md), [ScenarioWeatherLevelAndNightFlag](../behaviors/ScenarioWeatherLevelAndNightFlag.md), [ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture](../behaviors/ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture.md), [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [TestBattleModeVariable510](../behaviors/TestBattleModeVariable510.md)

## Notes

Read: the whole decompilation and the three loops in the disassembly; the character list collected from EnhancedBattleEvent only as far as its bounds. An older sheet under the address name described this function as the filler of a save snapshot block; that was wrong.

## Open questions

?: how the battle functions that test the word against 0xF300 use the single bits.
