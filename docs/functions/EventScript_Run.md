# EventScript_Run

- **Address:** `0x14023A868`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventScript_Run(void)`
- **Callers:** EventScript_TaskMain
- **Callees:** SceneTask_Start, SceneTask_WaitFrame, EventScript_InstructionLength, EventScript_FindOpcode, EventScript_FindInstruction, EventScript_IsSkipStop, SceneVar_Read, SceneVar_Write, SceneVar_Alu, SceneTask_Terminate and many opcode helpers

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The event interpreter: it walks the loaded event script one instruction at a time and carries out each opcode. It is the biggest function in the event code, with about 19,000 bytes and 3,700 decompiled lines.

## Behavior

- V: reads the script through the pointer `qword_140D40A90`, with the program counter in a local; each step loads the opcode byte at the counter and the operand bytes at +1 to +4 into locals.
- V: dispatches on the opcode through 13 binary-search `switch` blocks; about 170 distinct opcode values are handled in this function.
- V: advances the counter with EventScript_InstructionLength after each instruction.
- V: the end opcode 0xDB stops the script; it is also forced when `word_141874530` is set and none of the scene tasks 2 to 15 is running.
- V: before the main loop it scans the script with EventScript_FindOpcode for 0x92 instructions and, for units whose flags allow it, starts the task `sub_14024189C` for each.
- V: starts 21 task bodies through SceneTask_Start, waits with SceneTask_WaitFrame 74 times, reads variables with SceneVar_Read (15 times) and writes them with SceneVar_Write (14 times), and calls SceneVar_Alu directly for the variable opcodes.
- V: uses EventScript_IsSkipStop (twice) to find the next instruction that matters when it skips forward.
- I: opcodes that take time (waits, walks, messages, camera moves) are handled by starting a task and waiting for it, while simple opcodes run inline.
- V: at the start of an event it tests byte +36 (skip_once) of the EventId row of the event variable; when that is 0 it reads the OverrideEntryData row for g_BattleEntrySource and tests bytes +0x93, +0x94 and +0x95 (guest_join_panel, withdrawal_panel, betrayal_panel). I: a non-zero byte there acts like the EventId byte: g_EventSkipOnce is set to 1 (the event may be skipped only once); otherwise it is cleared (see the behaviour EntryRowMarksEventSkipOnce).
- V: the objective camera tour sub_1401EA2F0 is called from this function.
- V: a local flag set to 1 at the script start is cleared at the first instruction run while g_EventSkipFlags == 1; at that moment the EventId row of scene variable 39 with +0x1C (skip_fixup) == 1 and dword_142E8A134 == 0 makes it run a fixed staging sequence (EventState_MoveTask, EventUnitBlock_RunTask on fixed data, EventCmd_PlaceUnit for three units, ScenePreview_ClaimForUnit and SceneUnit_ApplyModeAndAction for event units 23, 131, 2, 52, 133 and 132, SceneUnit_SetFlag156 for 134..138, a palette copy and 96 frames of wait).
- V: at each script start it fills the word table qword_140783038 (drawing slots of the special characters 100..103) with 1000 = none; CharaRender_LoadMapLights reads it.
- V: the program counter is the dword at [rsp+44h]: a byte position in the event buffer, which starts with the script's 4-byte length, so the instruction at offset x of the script file is at position x + 4 (seen live 2026-12-08: an instruction at script offset 424 ran at position 428).
- V: the dispatch is a compare tree on the opcode in r9d, entered at 0x14023B42C after the per-instruction bookkeeping (the end flag [rsp+40h] cleared, the forced 0xDB test). An opcode no case takes reaches loc_14023F11B (r14d = 1, r13d = 0, r12 = the image base, end flag 1), which steps over the instruction and ends the run; opcode 0xE6 leaves the tree for that path at the `jnz` at 0x14023E9EF.
- V: loc_14023B63A is the step to the next instruction (r11d = [rsp+44h], then the loop head at 0x14023AD12 with r15d = 2); an instruction that finishes inline reaches it through 0x14023B604, which adds the instruction's length to the position and ends the run when the end flag is set.
- V: while the high dword of g_ScreenFade is 2 the loop head runs the skip scan at 0x14023AE3D: it steps forward from the current position to the next instruction EventScript_IsSkipStop accepts and runs only that one. The instructions between are not run, the jumps 0xD0..0xD5 among them. Seen live 2026-12-08 (event 43 replayed from the Chronicle, then skipped): the variable writes on both sides of an if / else built from 0xD0 / 0xD1 took effect, and the body of a loop closed by 0xD3 ran once (played through: one side, three times).
- V: opcode 0x43 (scene set-up) is the default arm of the switch for opcodes 0x2D to 0x44; its behavior, by mode:
- V: opcode 0x43, the section is the default arm of the switch for opcodes 0x2D to 0x44 that has no case of its own; no case for 0x43 exists in the switches around it, so opcode 0x43 reaches this arm.
- V: opcode 0x43, the mode is the byte at +1 of the instruction. The section does nothing else with the operand bytes at +2 and +3.
- V: opcode 0x43, waits four frames with SceneTask_WaitFrame before any branch.
- V: opcode 0x43, reads scene variable 508 with SceneVar_Read. When it is zero, the mode 1 and mode 6 branches run. When it is non-zero, those two are skipped and every other branch below still runs.
- V: opcode 0x43, mode 1 (variable 508 zero): when scene variable 39 is below 78, it calls NewGame_GiveStartItemsUnlessPlus, reads situation flag 19 (New Game+) from the record at qword_143CD9DE0 (offset 171 when bit 0 of the byte at offset 16 is set, otherwise offset 91), calls `sub_140227458` with that byte and ends the section at once. When variable 39 is 78 or more, it calls `sub_140227458` with 0 and continues with the later branches.
- V: opcode 0x43, mode 6 (variable 508 zero): for each slot from 2 to 14 it writes 0 to the qword at offset 0 and 0 to the qword at offset 8 of its block in the task table `off_140783088`, writes 1 to the qword at offset 16, writes 3 to the tag qword qword_140D40B38 of that slot, and calls `sub_1402F7F4C` for the slot, which waits until the runnable qword at block offset 144 is zero.
- V: opcode 0x43, mode 6 then reads scene variable 39 (300 sets dword_142FEC514 to 1, otherwise variable 100 is written 1), writes variable 81 as 1, clears the high dword of qword_142FF9E08, calls EventSequencer_TakeTurn(14, ...)`, sets dword_140D40850 to 5 and waits until it is zero, sets the low dword of qword_142FF9E00 to 1, writes variable 100 as 0 and clears dword_142FEC514.
- V: opcode 0x43, mode 6 then repeats the same slot reset for slots 2 to 14. The repeat loop leaves the mode operand at 15, so the mode 15 branch below also runs for a mode 6 instruction.
- V: opcode 0x43, modes 2 and 7 write 365 to scene variable 84 with SceneVar_Write.
- V: opcode 0x43, mode 3 loops over 21 units: for each unit whose flag byte at unk_141853CE5 (stride 512) has bits 0x30 clear, it adds 10 to the byte at unk_141853D0B with the same stride, capped at 100. The loop bound is 21, so the branch for index 21 and above is not reached.
- V: opcode 0x43, mode 4 loops over slots 0 to 20: for each slot where SceneObject_FindBySlot returns a unit, it reads ScenePreview_IndexOfSlot; when that is not -1 and ScenePreview_FindEntry on the record byte at unk_141853E71 (stride 512) gives a status other than -2 and the byte at offset 494 has bits 0x30 set, it calls SceneUnit_ResetAndQueue4(slot, 2, -31, -31, 0). Afterwards it waits 120 frames.
- V: opcode 0x43, mode 5 sets dword_142FF8280 to 1. Mode 8 sets dword_14185670C to 0.
- V: opcode 0x43, modes 9 and 10 write scene variable 83 as 1 and as 0.
- V: opcode 0x43, mode 11 reads word_142FEC530: a value of 1 is changed to 2 first. If the value is then 0, the section ends at once; otherwise it waits until word_142FEC530 is 0.
- V: opcode 0x43, mode 12 sets word_140D40900 to 0, word_140D4091C to 19 and word_140D408FC to 0, then calls `sub_140234990(19, 0)`.
- V: opcode 0x43, mode 13 copies byte 141854B2F to byte 141854D2F and byte 141854B30 to byte 141854D30. It sets the high bit of byte 141854D31 from byte 141854B31 and keeps its low seven bits. It calls ScenePreview_ShowEntry(8, 1), waits until word_140D407D0 is zero, then waits two more frames.
- V: opcode 0x43, mode 14 loops over slots 0 to 20 with SceneObject_FindBySlot. For each unit it found, it replaces the mode with ScenePreview_IndexOfSlot of that slot, so after the loop the mode is the value from the last unit found (-1, 0 to 20), or stays 14 when no unit was found. The branch then reads the bytes at 141853D2F and 141853D30 (stride 512) and calls SceneUnit_SetFlag156 for the units that match.
- V: opcode 0x43, mode 17 copies byte 141853F2F to byte 141854B2F and byte 141853F30 to byte 141854B30. It sets byte 141854B31 from byte 141853F31, except bits 4 to 6, which keep their old values. It calls ScenePreview_ShowEntry(7, 1), waits until word_140D407D0 is zero, then waits two more frames.
- V: opcode 0x43, mode 15 uses slot 3 and the byte at 141853F31; mode 16 uses slot 4 and the byte at 141854131. Each calls ScenePreview_SlotOfIndex with its slot number. When the result is not -1 it writes the words at 142FEF860, 142FEF862 and 142FEF864, writes the seven-byte record at unk_142FEC580 plus seven times the result (byte 0 = four times the low nibble of the source byte, bytes 4 and 6 = 0), calls `sub_140272F3C(result)` and calls `sub_14021F538(result, four times the low nibble)`.
- V: opcode 0x43, in modes 15 and 16 the source is a battle record given by number (record 1 for mode 15, record 2 for mode 16): word 142FEF860 gets its byte +0x4F, word 142FEF864 its byte +0x50 and word 142FEF862 bit 7 of its byte +0x51 (0x14023C54C..0x14023C598). The slot 3 and slot 4 passed to ScenePreview_SlotOfIndex are battle record numbers, and the seven-byte row is the one of that record's drawing slot.
- V: opcode 0x43, mode 18 calls EventRef_ResolveSlot(62, flag); when the result is 2000 the section ends. Otherwise it replaces the mode with ScenePreview_IndexOfSlot of the slot, calls `sub_140241080(slot, 0)`, sets qword_140D40940 to EventUnitStatus_RefreshNode, and then: when dword_140D40948 is not zero, it writes 0 to the qwords at offsets 96 and 104 of `off_140783088` and calls qword_140D40940 with the slot; otherwise it calls EventUnitStatus_RefreshNode with the slot.
- V: opcode 0x43, mode 19 calls `sub_1402B20C0`, sets a local flag that the 0xE3 transition body reads later, and when dword_143807794 equals 2 it sets the low dword of qword_142FF9E00 to 1. When dword_143807794 is not 2, the section ends there.
- V: opcode 0x43, mode 255 calls SceneVar_Alu(190, 48, 0, ...), sets word_140D40910 to 1 and waits until it is zero, calls SceneVar_Alu(176, 48, 2, ...), sets word_140D40910 to 1, clears qword_14114A0F6, dword_14114A0FE and word_14114A102, waits until word_140D40910 is zero, and calls `sub_1402694E4` for each entry of the list that starts at qword_140D3A410.
- V: opcode 0x43, any other mode value, including 0 and 20 to 254, has no branch and only waits the four frames.
- V: opcode 0x43, after any branch the section ends at the common exit, which moves the script position past the current instruction (the same exit as the other opcodes that finish without a jump).
- V: opcode 0x43, the mode 1, mode 6, mode 11 and mode 18 branches can end the section early, which skips the branches after them.
- V: at its start (unless word_140D408E8 is set) it waits for tasks 2 to 13 of the second task table to end (SceneTask_WaitEnded) and then for sub_1402737D8 to return 0, before the first instruction runs. Seen live 2026-12-07: an event started while a unit's command menu was up (task 8, BattleCommand_MenuTaskEntry) waited until the command was chosen, then ran.
- V: after that it resets g_EventCharaDrawSlots (all four words 1000), so references 100 to 103 name nothing until an instruction of the script fills them: the instruction handled at 0x14023C8D0 (its opcode not yet named) creates a scene object in the first free slot of 21 and stores that slot in word n (its operand byte +3).
- V (read 2026-12-09, and traced live): each instruction is fetched at 0x14023B01E with ecx = the opcode, rax = the script base, r14 = the first operand byte and the instruction's offset in the stack slot at rbp - 0x40; jump searches go through EventScript_FindOpcode / EventScript_FindInstruction, so one hit there is one executed instruction (seen: a choice's copy into a variable ran as VarZero, VarAddVar from variable 24, VarAdd, then the next DisplayMessage).
- V (2026-12-26): a write to the event words by drawing slot is tested against 21 words by the compiler (0x14023D618): the 22nd slot ends the program (0x1404200F8). The same test stands in EventUnitRows_Reset and twice in the scene's request handling (0x14023A146, 0x14023A1FD).

## State touched

- Calls: [SceneTask_Start](SceneTask_Start.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [EventScript_InstructionLength](EventScript_InstructionLength.md), [EventScript_FindOpcode](EventScript_FindOpcode.md), [EventScript_FindInstruction](EventScript_FindInstruction.md), [EventScript_IsSkipStop](EventScript_IsSkipStop.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md), [SceneVar_Alu](SceneVar_Alu.md), [SceneTask_Terminate](SceneTask_Terminate.md)
- Reads: [g_CharaRenderer](../globals/g_CharaRenderer.md)
- Writes: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Appears in flows: [BattleEventStartFlow](../flows/BattleEventStartFlow.md)
- Called by: [EventScript_TaskMain](EventScript_TaskMain.md)
- Called by event opcodes: [0x1F](../opcodes/README.md), [0x43](../opcodes/README.md)
- Observed behaviours: [BattleMapIdPathsAndTheirWidths](../behaviors/BattleMapIdPathsAndTheirWidths.md), [EntryRowMarksEventSkipOnce](../behaviors/EntryRowMarksEventSkipOnce.md), [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md), [EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping](../behaviors/EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping.md), [EventScriptPositions](../behaviors/EventScriptPositions.md), [EventScriptWordUse](../behaviors/EventScriptWordUse.md), [EventScriptsNameUnitsByARecordByte](../behaviors/EventScriptsNameUnitsByARecordByte.md), [NewGameCadetsJoinFromEntryKey392](../behaviors/NewGameCadetsJoinFromEntryKey392.md), [PerUnitArraysInsideBattleObjectsAreTwentyOneWide](../behaviors/PerUnitArraysInsideBattleObjectsAreTwentyOneWide.md), [PseudoEffectWordIsASixteenBitEventOperand](../behaviors/PseudoEffectWordIsASixteenBitEventOperand.md), [ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture](../behaviors/ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture.md), [StoryDismissesPartyUnitsByCharacterByte](../behaviors/StoryDismissesPartyUnitsByCharacterByte.md), [StoryStepCountsTheStoryScenes](../behaviors/StoryStepCountsTheStoryScenes.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)
- Reads tables: [NxdDataEventId](../tables/NxdDataEventId.md), [NxdDataOverrideEntryData](../tables/NxdDataOverrideEntryData.md)

## Notes

Opcode semantics are spread through the function; per-opcode sheets would document the individual cases. The loaded script layout and lengths are described on EventScript_InstructionLength and EventScript_LoadIntoBuffer.

## Open questions

The behavior of each opcode case.
