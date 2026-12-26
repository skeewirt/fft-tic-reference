# EventRef_ResolveSlot

- **Address:** `0x140226A18`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventRef_ResolveSlot(uint32_t ref, char flag)`
- **Callers:** About 64 call sites in 20 routines, the widest-used resolver of the event code: EventScript_Run (32 call sites), EventSubScript_RunTask (8), EventMessage_Task (5), and about 13 others such as sub_140240144, sub_1402404CC, sub_140241BD0 and sub_140242140.
- **Callees:** ScenePreview_FindEntry, sub_140272538, ScenePreview_IndexOfSlot (ref 105 only), SceneObject_FindBySlot (ref 105 only), ScenePreview_SlotOfIndex, SceneVar_Read (argument 39)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a script reference id into the slot number of the object it names. Most event opcodes call it to find their target; it returns 2000 when nothing matches.

## Behavior

- V: `ref` is the reference id, taken as 32 bits. Callers pass a signed 16-bit operand read from the instruction, or a constant such as 2, 23, 52, 62 or 131 to 138. `flag` is stored into a local that is overwritten before any read on every path, so the result does not depend on it; most callers pass 1.
- V: step 1 looks `ref` up with ScenePreview_FindEntry, which compares the low 8 bits. Only when that finds nothing, and `ref` is 162, 163 or 1 to 73, it asks sub_140272538 for the record index of the unit id. If the index is 0 to 20 and byte +401 of that record is 120 to 124, `ref` becomes that byte.
- V: ref 104 scans records 0 to 15 for the first whose byte +5 has bit 0 or bit 1 set, and sets `ref` to that record's byte +401. If none is found it returns 2000.
- V: ref 105 scans slot numbers 0 to 20 for an object (SceneObject_FindBySlot) whose preview index (ScenePreview_IndexOfSlot) names a record with byte +440 non-zero, and sets `ref` to that record's byte +401. If none matches, it looks up refs 1, 2 and 3 in turn and keeps the first with a non-negative status. If none qualifies, or the record it stopped on has bit 0x04 of byte +97 set, it returns 2000.
- V: refs 100 to 103 do not give a slot. They return the 16-bit value at index (ref - 100) of the table `qword_140783038`, and a stored 1000 becomes 2000.
- V: otherwise it calls ScenePreview_FindEntry(ref) for the record and status. A negative status other than -2 returns 2000, unless SceneVar_Read(39) equals 404.
- V: it finds the record's index k (0 to 20) by comparing pointers over the 21 records, using 21 when there is no match, and calls ScenePreview_SlotOfIndex(k). It returns 2000 when that is -1 or when bit 0 of the record's byte +98 is set. Otherwise it returns the slot number, 0 to 255.
- V (seen live 2026-12-07): event 43 run in a random battle: its references 0x20, 0x82 and 0x1B (Wiegraf, Gustav and a marker in the stock scene) matched nothing and their instructions did nothing, while its reference 1 resolved to Ramza's scene slot (5; references 4 and 7 to nothing). Ramza's move to tile (0, 3) came from opcode 0x5F, which writes the tile into the preview entry of key 1, not through this function.
- V (seen live 2026-12-07): with g_EventCharaDrawSlots set to Ramza's and an enemy's scene slots (ScenePreview_SlotOfIndex of their battle records) right after EventScript_Run's reset, a script naming them 100 and 101 played the event's own motions (0x11 with the pose pages loaded by 0x58 / 0x59) and offset moves (0x3B) on those two battle units.
- V (2026-12-26): a number it does not know by itself goes to ScenePreview_FindEntry, which looks at its low byte alone: 277 is unit 21 (the game's event 205 writes it so once, in instruction 0x4E, and names the same unit 21 everywhere else), 256 would be unit 0, 2000 unit 208.
- V (2026-12-26): 0 is no special number here: it finds the first unit in use whose event number is 0. 'Everybody' is SceneGroup_ResolveId's meaning of 0.

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [ScenePreview_IndexOfSlot](ScenePreview_IndexOfSlot.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ScenePreview_SlotOfIndex](ScenePreview_SlotOfIndex.md), [SceneVar_Read](SceneVar_Read.md)

## Referenced by

- Appears in flows: [BattleEventStartFlow](../flows/BattleEventStartFlow.md)
- Called by: [EventBalloon_MeasureWidth](EventBalloon_MeasureWidth.md), [EventBlock_ApplyOperands](EventBlock_ApplyOperands.md), [EventMoveTargets_Rewrite](EventMoveTargets_Rewrite.md), [EventObject_MoveWorker](EventObject_MoveWorker.md), [EventPreviewUnit_StageSlot](EventPreviewUnit_StageSlot.md), [EventSubScript_RunTask](EventSubScript_RunTask.md), [EventUnitMove_Task](EventUnitMove_Task.md), [EventUnitStatus_ApplyTask](EventUnitStatus_ApplyTask.md), [EventUnitStatus_SetBit](EventUnitStatus_SetBit.md), [EventUnit_WaitIdle](EventUnit_WaitIdle.md), [SceneGroup_ResolveId](SceneGroup_ResolveId.md), [ScenePlacement_WritePair](ScenePlacement_WritePair.md), [SceneUnit_ApplyFlagRow](SceneUnit_ApplyFlagRow.md), [SceneUnit_Oscillate120](SceneUnit_Oscillate120.md), [SceneUnit_ZeroPosAndReset](SceneUnit_ZeroPosAndReset.md)
- Called by event opcodes: [0x2C](../opcodes/README.md), [0x44](../opcodes/README.md), [0x46](../opcodes/README.md), [0x5C](../opcodes/README.md), [0x7F](../opcodes/README.md)
- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md), [CharacterNumbersAboveTheGenericOnes](../behaviors/CharacterNumbersAboveTheGenericOnes.md), [EventScriptsNameUnitsByARecordByte](../behaviors/EventScriptsNameUnitsByARecordByte.md), [EventViewerReplayBattle](../behaviors/EventViewerReplayBattle.md), [SceneScriptsNameStoryCharactersByCharacterByte](../behaviors/SceneScriptsNameStoryCharactersByCharacterByte.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)

## Notes

Fixed values in the code: 2000 for no match, 1000 in the qword_140783038 table, the ref ranges 1 to 73, 100 to 105, 120 to 124 and 162 to 163. In EventScript_Run the first call reads the reference as a signed 16-bit operand at instruction offset 1.

## Open questions

What record bytes +5, +98, +401 and +440 mean; why refs 100 to 105 exist and what the scans behind 104 and 105 select; what SceneVar_Read(39) equal to 404 means. Step 7 reads byte +98 with no null test: if no record matched but ScenePreview_SlotOfIndex(21) finds an object, the read would go through a null pointer. Not confirmed whether that can happen.
