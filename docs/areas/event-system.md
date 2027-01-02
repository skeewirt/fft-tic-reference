# Event system

The event variable store, the cooperative task and thread scheduler, the event interpreter with its script loader and scanners, the dialogue, sprite, colour and camera tasks, and the helpers the event opcodes share.

Functions: 389, Structures: 41, Globals: 15, Registries: 6, File formats: 5, Flows: 8, Observed behaviours: 53, Tables: 29.

## Functions (389)

| Name | Address | Purpose |
|---|---|---|
| [AfterBattle_ShowBraveFaithWarnings](../functions/AfterBattle_ShowBraveFaithWarnings.md) | `0x1402C6514` | The after-battle scene task (event opcode 0x78, mode 5) that shows each Brave / Faith warning AfterBattle_ListBraveFaithWarnings lists: the unit's panel and the line its voice says. |
| [AfterBattle_ShowLeavingUnits](../functions/AfterBattle_ShowLeavingUnits.md) | `0x1402C72B8` | The after-battle scene task (event opcode 0x78, mode 6) that shows each unit AfterBattle_ListLeavingUnits lists (the Desertion page, the unit's line) and then empties its save record. |
| [AudioQueue_WaitIdle](../functions/AudioQueue_WaitIdle.md) | `0x140340088` | Blocks the calling event thread until the audio command queue has nothing running and nothing queued. |
| [BannerWords_FillQuads](../functions/BannerWords_FillQuads.md) | `0x1402DF154` | Fills the gradient quads of one banner (a row of word cells) from the legacy banner tables. |
| [Battle_CheckEventsForNoUnit](../functions/Battle_CheckEventsForNoUnit.md) | `0x1402025E0` | Runs the battle's event check when no unit's turn stands behind it. |
| [BattleEvent_StartFromVar39](../functions/BattleEvent_StartFromVar39.md) | `0x140236378` | Starts the event script whose number is in scene variable 39 as task 1 of the second task table, from inside a running battle. |
| [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md) | `0x140239294` | Evaluates one word of the battle trigger-condition list: the opcode and the next four words (sign-extended). |
| [BattleEventCond_FindUnit](../functions/BattleEventCond_FindUnit.md) | `0x140239144` | Finds the battle unit record a battle condition names: by event unit number first, by character number second. |
| [BattleTurn_EndEventCheck](../functions/BattleTurn_EndEventCheck.md) | `0x140204B78` | The battle's event check at the end of a unit's turn: probes the battle's end check and starts the event it parks, else lets the battle go on to the next turn. |
| [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md) | `0x14020261C` | One of the battle's event checks during a unit's turn (the battle's end check, BattleMsg_Dispatch kind 8, for the unit of the turn object): at the turn's start and after each move or action; when the check starts an... |
| [ChapterPicture_Show](../functions/ChapterPicture_Show.md) | `0x14033CCF0` | Shows one of the 13 full screen pictures of the event instruction 0x7D: the chapter titles (0 to 6), Game Over (7) and the pictures of the ending (8 to 12). |
| [DspDesc_CallBackend0](../functions/DspDesc_CallBackend0.md) | `0x140608A1C` | Slot 0 of the 20-slot descriptor table at 0x14065CB00: packs a parameter block from a state object and calls the first function of the backend table that `sub_140609E2C` returns. |
| [DspDesc_CallBackend1](../functions/DspDesc_CallBackend1.md) | `0x140608A74` | Slot 1 of the descriptor table at 0x14065CB00: the same parameter block as slot 0, passed with two extra arguments to the second function of the backend table. |
| [DspDesc_ResetParamsAndFinish](../functions/DspDesc_ResetParamsAndFinish.md) | `0x140608BCC` | Slot 7 of the descriptor table at 0x14065CB00: sets the first two parameters to 1.0 and calls the state's virtual function at offset 40. |
| [DspDesc_ReturnArg](../functions/DspDesc_ReturnArg.md) | `0x140608B20` | Slots 5 and 15 of the descriptor table at 0x14065CB00: returns its second argument unchanged. |
| [DspDesc_SetParam](../functions/DspDesc_SetParam.md) | `0x140608B24` | Slot 6 of the descriptor table at 0x14065CB00: sets one of three float parameters of a state object from a normalised value. |
| [DspDesc_Vfunc16](../functions/DspDesc_Vfunc16.md) | `0x14060242C` | Slot 2 of the descriptor table at 0x14065CB00: calls the object's virtual function at offset 16. |
| [DspDesc_Vfunc24](../functions/DspDesc_Vfunc24.md) | `0x1406024EC` | Slot 3 of the descriptor table at 0x14065CB00: calls the object's virtual function at offset 24. |
| [DspDesc_Vfunc32](../functions/DspDesc_Vfunc32.md) | `0x140608AE4` | Slot 4 of the descriptor table at 0x14065CB00: calls the object's virtual function at offset 32 with the fields of an input block and an output block. |
| [DspDesc_Vfunc40](../functions/DspDesc_Vfunc40.md) | `0x140463CB8` | Slot 8 of the descriptor table at 0x14065CB00: calls the object's virtual function at offset 40. |
| [Errand_IsAnnounced](../functions/Errand_IsAnnounced.md) | `0x1402EDF58` | Whether a new errand is told to the player. |
| [Errand_NotifyNew](../functions/Errand_NotifyNew.md) | `0x1402EDF94` | Counts the errands a town the player knows has begun to offer and queues the message about them. |
| [EventAngle_Quantize](../functions/EventAngle_Quantize.md) | `0x140240408` | Stores a copy of an angle rounded down to a multiple of 4096 in a global, for angles from -16384 to 16383. |
| [EventBalloon_FaceOfUnit](../functions/EventBalloon_FaceOfUnit.md) | `0x140221798` | The face number and colour an event balloon shows beside its text. |
| [EventBalloon_MeasureWidth](../functions/EventBalloon_MeasureWidth.md) | `0x140221C00` | Works out the width of an event balloon. |
| [EventBalloon_StartTyping](../functions/EventBalloon_StartTyping.md) | `0x1402F0E04` | Starts the typing of a balloon record (EventBalloonRecord). |
| [EventBalloon_TypeStep](../functions/EventBalloon_TypeStep.md) | `0x1402F0E68` | One step of the typing of a balloon record. |
| [EventBlock_ApplyOperands](../functions/EventBlock_ApplyOperands.md) | `0x1402355E0` | The callback installed by opcode 0x28: resolves the unit named by its operands and gives it a 128-byte block, a doubled count and a fixed value, using a block helper. |
| [EventCamera_MoveTask](../functions/EventCamera_MoveTask.md) | `0x1402401A8` | The task started by event opcode 0x1B: moves the camera from its current state to six target values over a number of frames. |
| [EventChain_Find](../functions/EventChain_Find.md) | `0x14033D840` | Looks an event number up in a 9-entry table of chained events and records the entry's two bytes. |
| [EventChannel_BindStepTask](../functions/EventChannel_BindStepTask.md) | `0x1402421AC` | The task started by event opcode 0x6B: releases a keyed object, binds or selects its channel, then runs the same frame loop as opcode 0x6A. |
| [EventChannel_StepTask](../functions/EventChannel_StepTask.md) | `0x14024223C` | The task started by event opcode 0x6A: runs a per-frame refresh of a keyed object's channel for a set number of frames, then releases or keeps the key. |
| [EventCharaSprite_SetTable256Entry](../functions/EventCharaSprite_SetTable256Entry.md) | `0x1400D1B74` | Loads a table-256 (PostEffectGlare) row into a sub-object of the unit sprite renderer and sets how long the change takes. |
| [EventColor_Task](../functions/EventColor_Task.md) | `0x14023FA14` | The task started by event opcode 0x1A: applies a screen colour change and waits out its duration. |
| [EventColorPath_Task](../functions/EventColorPath_Task.md) | `0x14023FB30` | The task started by event opcode 0x3E: moves three values in a straight line from a start triple to an end triple, two frames per step, passing each step to `sub_1402F4618` with the operand's value byte, then ends. |
| [EventControl_ApplyCarry](../functions/EventControl_ApplyCarry.md) | `0x14021EEC4` | When an event script starts, restores auto-advance and fast-forward from the previous event if the new event's EventId row allows it. |
| [EventControl_CarryToNextEvent](../functions/EventControl_CarryToNextEvent.md) | `0x14021F14C` | When an event script ends, saves whether auto-advance and fast-forward were on so a chained event can start with them. |
| [EventControl_IsAutoAdvancing](../functions/EventControl_IsAutoAdvancing.md) | `0x1401DB498` | True when dialogue auto-advance should act this frame: the overlay is in its running state, auto is on and no fast-forward hold is in progress. |
| [EventControl_PausedTick](../functions/EventControl_PausedTick.md) | `0x1401DB978` | Paused frame of the event overlay: accepts the completed hold as a skip (state 3) or resumes on the pause / back action. |
| [EventControl_Reset](../functions/EventControl_Reset.md) | `0x1401DB370` | Clears the event pause overlay state on frames where no event script tick ran. |
| [EventControl_RunningTick](../functions/EventControl_RunningTick.md) | `0x1401DB6C4` | The unpaused frame of the event overlay: toggles dialogue auto-advance on action 91 and runs the fast-forward hold (actions 89 / 90) with its press gate and its one-second ramp. |
| [EventControl_SetGuide](../functions/EventControl_SetGuide.md) | `0x1401DB560` | Gives a running scene a row of buttons of its own. |
| [EventControl_ShowFastForwardLabel](../functions/EventControl_ShowFastForwardLabel.md) | `0x1401DBD14` | Shows or hides the fast-forward indicator of the dialogue window and remembers it in EventControl +44. |
| [EventControl_TryOpenPause](../functions/EventControl_TryOpenPause.md) | `0x1401DBC24` | Opens the event pause overlay on the pause action and picks its button hints: with Skip when EventSkip_IsAvailable is true, without it otherwise. |
| [EventControl_Update](../functions/EventControl_Update.md) | `0x1401DB3CC` | Per-frame state machine of the event pause overlay (state 0 off, 1 running, 2 paused, 3 skip chosen). |
| [EventControl_UpdateGuide](../functions/EventControl_UpdateGuide.md) | `0x1401DBD54` | Chooses the button guide shown under an event: 503 while fast-forward is held or running, 504 in auto-advance, otherwise 501 / 506 for five seconds after an input. |
| [EventCounter_Task](../functions/EventCounter_Task.md) | `0x14023FA9C` | The task started by event opcode 0x41: runs without returning on its own, adding to the shared 16-bit counter on a repeating frame cycle until the skip test ends it. |
| [EventDataLoad_Poll](../functions/EventDataLoad_Poll.md) | `0x140274324` | A state machine that starts a table-selected game data read for the current track index and reports busy until the read and a timed delay have finished; it is the busy test that opcode 0x8A waits on, through... |
| [EventEffect_Start](../functions/EventEffect_Start.md) | `0x140273708` | Starts the effect an event script asked for: builds a small request record, fills its flag bytes and calls Effect_SelectForAbility with the effect word. |
| [EventEndSlate_ShowTask](../functions/EventEndSlate_ShowTask.md) | `0x14021EB40` | The task started by event opcode 0xEC: adds the end-slate UI add-on, plays its language-keyed state and its Show state, waits until the state ends or the skip test passes, then removes the add-on. |
| [EventFlagWait_Task](../functions/EventFlagWait_Task.md) | `0x14023589C` | The task started by event opcode 0x8B: waits frame by frame until the global dword_140CDB824 becomes zero, then ends. |
| [EventId_IsContinuousBattle](../functions/EventId_IsContinuousBattle.md) | `0x1402479A0` | Tells whether an event's EventId row links a continuous battle (a link of kind 289 with a non-zero row). |
| [EventId_TestByte27](../functions/EventId_TestByte27.md) | `0x140254ABC` | Returns 0 when event variable 39's EventId row byte +0x27 is non-zero, else 0x10002. |
| [EventIdDatabase_Build](../functions/EventIdDatabase_Build.md) | `0x1401DC338` | Builds the event-to-scenario map once: which ScenarioId row holds the dialogue of each event, and which EventId rows have no event number. |
| [EventIdDatabase_Construct](../functions/EventIdDatabase_Construct.md) | `0x1401DBFF8` | Constructor of the EventIdDatabase object kept in qword_143CD9DF0 (created in sub_1400B2738). |
| [EventIdDatabase_GetScenario](../functions/EventIdDatabase_GetScenario.md) | `0x1401DC2B8` | Returns the ScenarioId row key of an event number. |
| [EventIdDatabase_HasScenario](../functions/EventIdDatabase_HasScenario.md) | `0x1401DC240` | Tells whether an event number has a ScenarioId row. |
| [EventLookSet_Select](../functions/EventLookSet_Select.md) | `0x1402459E0` | Chooses the set of eight portraits an event's balloons can show in place of their speakers' own. |
| [EventMapTitle_DrawSweep](../functions/EventMapTitle_DrawSweep.md) | `0x140302318` | Builds four 184-byte map-title draw records for one sweep value into a 736-byte buffer and links them into the draw list; the layout argument (0 or 1) chooses the record variant and the link order. |
| [EventMapTitle_LoadTexture](../functions/EventMapTitle_LoadTexture.md) | `0x140302B68` | Loads the map-title texture file chosen by scene variable 51 (maptitle_%03d.tex) into a 10,240-byte buffer, unless the enhanced-build test says it is not needed; the 0x91 handler calls it before starting the sweep task. |
| [EventMapTitle_SweepTask](../functions/EventMapTitle_SweepTask.md) | `0x14030299C` | The task started by event opcode 0x91: runs three sweeps of a 0-to-255 value over frames (up, hold at 255, sweep again with the second layout), one draw and one frame per value, using the operand 3 step, and ends... |
| [EventMenu_NodeListTask](../functions/EventMenu_NodeListTask.md) | `0x1402E38E4` | The generic list task of the event-side menu nodes: draws the node's window and title text, then loops on input until the node closes. |
| [EventMenu_WaitThenListTask](../functions/EventMenu_WaitThenListTask.md) | `0x1402E9A1C` | Task of nodes 10 and 56 of the event menu node tables: waits until the battle is idle, then runs the generic node list task. |
| [EventMessage_Scripted](../functions/EventMessage_Scripted.md) | `0x1402DB09C` | The dialogue-window task used by the first task table: it shows a scripted event message, pages through the text and waits for the player. |
| [EventMessage_ShowBalloon](../functions/EventMessage_ShowBalloon.md) | `0x14022284C` | Runs one dialogue balloon of the event window in the Enhanced build, from its opening to the press that closes it; for a choice line it runs the choice and writes the picked option to event variable 24. |
| [EventMessage_Task](../functions/EventMessage_Task.md) | `0x1402238C4` | The dialogue-window task: it shows an event message in a speech window, pages through the text and waits for the player. |
| [EventMode_Dispatch](../functions/EventMode_Dispatch.md) | `0x1402CB9E8` | Starts the helper task an event opcode 0x78 asks for, by its mode (operand 1) and argument (operand 2). |
| [EventMode_DispatchTask](../functions/EventMode_DispatchTask.md) | `0x14023354C` | The task started by event opcode 0x78: clears a global and hands the task's mode and argument to the mode dispatcher, which starts one of several helper tasks. |
| [EventMoveTargets_Rewrite](../functions/EventMoveTargets_Rewrite.md) | `0x1402404CC` | Rewrites the operands of the next opcode 0x19 from the vectors of two units and, in mode 0, adds an angle target equal to the current angle plus the shortest turn to a fixed angle table. |
| [EventMusic_LoadTrack](../functions/EventMusic_LoadTrack.md) | `0x1401D7450` | Starts background music track number `track` on channel `channel` of the global sound object, which is the body of opcode 0x84 with channel 9: a cache hit is handed to a replay helper, and a miss replaces that... |
| [EventNode_PlayShow](../functions/EventNode_PlayShow.md) | `0x14013BA64` | When a global byte is set, marks a UI node and plays its Show state. |
| [EventNode_SetFromTable224](../functions/EventNode_SetFromTable224.md) | `0x14013B9D4` | Finds the table-224 entry for two keys and passes its text offset to the GUI target of a UI node. |
| [EventObject_MoveTask](../functions/EventObject_MoveTask.md) | `0x140240100` | The task started by event opcode 0x6E: tags itself as a move task and runs the movement worker for the object named in its operands. |
| [EventObject_MoveWorker](../functions/EventObject_MoveWorker.md) | `0x14023FC54` | Movement worker for opcode 0x6E: moves a unit record from its current position to three 16-bit targets over a number of frame steps, shaped by a curve mode. |
| [EventPad_UpdateRepeat](../functions/EventPad_UpdateRepeat.md) | `0x1402EBDE0` | Updates the held-button auto-repeat state used while the event system runs; only the scheduler slot (task index 16) does the work. |
| [EventPanel_PickRow](../functions/EventPanel_PickRow.md) | `0x14033D5C4` | The second half of the 0x7D task: shows the full screen picture the row number stands for (a chapter title, Game Over, a picture of the ending) and runs the branch for the kind of the row. |
| [EventPanel_QueueAndWait](../functions/EventPanel_QueueAndWait.md) | `0x14033D4C0` | The kind-1 branch of EventPanel_PickRow: queues the value 50 in a two-entry queue, waits until the queue is released, then calls the callback sub_1402B1F08 with 1 and changes the global dword_1411A7D08 from 1 to 2. |
| [EventPanel_ShowTask](../functions/EventPanel_ShowTask.md) | `0x140233E64` | The task started by event opcode 0x7D: takes a turn in the shared sequencer, then shows a panel chosen by its operand from a language-dependent table and waits for that panel's work to finish. |
| [EventPanel_ShowWaitTask](../functions/EventPanel_ShowWaitTask.md) | `0x140221564` | The task started by event opcode 0xAB when the enhanced flag is set: shows the UI table row named by its operand on the panel and waits until the panel closes or the skip test passes. |
| [EventPreviewUnit_StageSlot](../functions/EventPreviewUnit_StageSlot.md) | `0x140214284` | Finds a preview-unit slot for a 16-bit reference, copies its 512-byte record into the staging buffer and sets the staged flag. |
| [EventPreviewUnits_RunFrames](../functions/EventPreviewUnits_RunFrames.md) | `0x140214A70` | Runs the per-frame preview-unit update for opcode 0xC1: it applies flagged preview-unit slots and, when any were flagged, waits while the UI reports busy. |
| [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md) | `0x140226A18` | Turns a script reference id into the slot number of the object it names. |
| [EventRef_ResolveSlotForMessage](../functions/EventRef_ResolveSlotForMessage.md) | `0x1402DE204` | The message code's copy of EventRef_ResolveSlot: turns a script reference id into the slot of the object it names (2000 when none). |
| [EventScene_QueueHelpText](../functions/EventScene_QueueHelpText.md) | `0x1402C08C0` | Prepares a unit preview scene task: it builds the preview sprite record for the selected party unit, queues the shared help-text id as render command 12 and starts the event task. |
| [EventScript_FindInstruction](../functions/EventScript_FindInstruction.md) | `0x1402425D0` | Scans the loaded event script for an instruction with a given opcode (or an alternative opcode) whose first operand byte has a given value. |
| [EventScript_FindOpcode](../functions/EventScript_FindOpcode.md) | `0x1402426BC` | Scans the loaded event script from a byte offset for the next instruction with a given opcode and returns its offset. |
| [EventScript_InstructionLength](../functions/EventScript_InstructionLength.md) | `0x1402CBE2C` | Returns the length in bytes of the event script instruction at a pointer: one opcode byte plus its operand bytes. |
| [EventScript_IsSkipStop](../functions/EventScript_IsSkipStop.md) | `0x14021F1B4` | Decides whether a given opcode counts as a stopping point when the interpreter skips forward through a script. |
| [EventScript_LoadCurrent](../functions/EventScript_LoadCurrent.md) | `0x14023F37C` | Loads the event the game is currently on, if it is not already loaded. |
| [EventScript_LoadFile](../functions/EventScript_LoadFile.md) | `0x1402F3BC4` | Loads one event script file from the game's script folder into a caller buffer. |
| [EventScript_LoadIntoBuffer](../functions/EventScript_LoadIntoBuffer.md) | `0x1402340A4` | Loads an event script into the shared 10,240-byte event buffer and substitutes a variant for a few special events. |
| [EventScript_ReadDword](../functions/EventScript_ReadDword.md) | `0x1402F0C48` | Reads a 4-byte little-endian operand from script memory. |
| [EventScript_Run](../functions/EventScript_Run.md) | `0x14023A868` | The event interpreter: it walks the loaded event script one instruction at a time and carries out each opcode. |
| [EventScript_SkipTick](../functions/EventScript_SkipTick.md) | `0x14023987C` | The event fast-forward tick: while the skip action is held it raises the skip state that makes the event text advance. |
| [EventScript_TaskMain](../functions/EventScript_TaskMain.md) | `0x14023A830` | The entry function of the event interpreter task: loads the current event, adjusts one global flag, and runs the interpreter. |
| [EventScript_WaitUntilVarAtLeast](../functions/EventScript_WaitUntilVarAtLeast.md) | `0x140242A08` | Event instruction 0x7E: waits until a variable reads at least a value. |
| [EventSequence_RecordTask](../functions/EventSequence_RecordTask.md) | `0x140233558` | The task started by event opcode 0x76: takes a turn in the shared sequencer, then records two values per frame into a history until the task is stopped. |
| [EventSequencer_TakeTurn](../functions/EventSequencer_TakeTurn.md) | `0x1402334FC` | Waits for the shared sequencer to be free, claims it by writing the caller's tag, waits until it is released, and ends the caller when the flag word at word_140D408F8 is 1. |
| [EventSkip_IsAvailable](../functions/EventSkip_IsAvailable.md) | `0x140239834` | Says whether the running event script may be skipped now. |
| [EventSkip_IsViewerEvent](../functions/EventSkip_IsViewerEvent.md) | `0x1402397F8` | The second way an event becomes skippable: event variable 508 set (an event started from a viewer path), with the event number outside 410..425 and a blocking flag clear. |
| [EventSlot_LoadTrack](../functions/EventSlot_LoadTrack.md) | `0x1402B1D58` | Loads a music track number into an event music slot when that slot is free. |
| [EventSlot_SetParam](../functions/EventSlot_SetParam.md) | `0x1402B1FB4` | Stores an event parameter record: -996, 100 * level / 127 and b into xmmword_140D3A910, and level into dword_1418623B8, when qword_1418623A8 is set. |
| [EventSlots_ResetAll](../functions/EventSlots_ResetAll.md) | `0x1402B2004` | Resets the event's parameter slots and empties the event sound entry list. |
| [EventSound_SetStateParameter](../functions/EventSound_SetStateParameter.md) | `0x1401D721C` | Sets the event sound state parameter from a SeadStateParameter key. |
| [EventSoundEntry_Append](../functions/EventSoundEntry_Append.md) | `0x1401D7AF8` | The body of opcode 0xA6: looks the id up in data table 280 and then, through a value in that row, in data table 279; when both rows are valid it creates a 56-byte sound resource that carries the id and appends it to... |
| [EventSoundEntry_SetStateById](../functions/EventSoundEntry_SetStateById.md) | `0x1401D7CF0` | The body of opcode 0xA7: for every entry in the sound object's entry list whose id equals the operand, stops its resource if one is held, and sets the entry's state byte to 4. |
| [EventSoundGroup_Play](../functions/EventSoundGroup_Play.md) | `0x1402F1868` | Plays the four sound effects of one event sound group. |
| [EventSprite_ApplyPalette](../functions/EventSprite_ApplyPalette.md) | `0x1402735F0` | Gives a unit one of the 16 palettes of the event sprite on page `side`: the body of opcode 0x7F, also called by SceneUnit_RequestMotion in one event. |
| [EventSprite_BindUnit](../functions/EventSprite_BindUnit.md) | `0x140273468` | Gives an event sprite page to one unit: copies a strip of that unit's own sprite data into the page below the event picture and makes the unit the page's owner. |
| [EventSprite_CopyToPage](../functions/EventSprite_CopyToPage.md) | `0x1402732A0` | Copies the event character block that EventSprite_LoadTask read into the extra sprite page named by g_EventSpriteLoadSide: its sequence offsets become pointers, its frame records, palettes and picture are copied, and... |
| [EventSprite_LoadTask](../functions/EventSprite_LoadTask.md) | `0x140233EA0` | The task started by event opcode 0x58: loads the sprite data for an event character into memory for one of two display sides, then ends. |
| [EventState_MoveTask](../functions/EventState_MoveTask.md) | `0x14023F520` | The task started by event opcode 0x19: moves up to seven state-block values toward the operand targets over the operand step count, then writes the final values and ends. |
| [EventStateTrack_RunTask](../functions/EventStateTrack_RunTask.md) | `0x140234E04` | The task started by event opcode 0x1D: turns the 0x19 instructions of the block up to the next 0x1E into seven piecewise tracks, one per state value, and plays them frame by frame until the last track ends or the... |
| [EventSubquestPanel_Run](../functions/EventSubquestPanel_Run.md) | `0x140214CEC` | Shows a sub-quest UI panel that holds the opcode 0xAC operand, blocks until one of the input keys 0x15, 0x1A or 0x1B is active, then hides and releases the panel. |
| [EventSubScript_RunTask](../functions/EventSubScript_RunTask.md) | `0x1402358C8` | The task started by event opcode 0x2A: runs the instructions after 0x2A up to 0x2B as a parallel script, dispatching each opcode to unit, scene-variable and wait helpers, and ends when the block ends or the skip test... |
| [EventTable226_FindRecord](../functions/EventTable226_FindRecord.md) | `0x140245A2C` | Looks up one record of table 226 by key and stores the record pointer in the output slot. |
| [EventTask_Start](../functions/EventTask_Start.md) | `0x1402BA5AC` | Starts a task in the first task table: resets the slot's block, marks it runnable and records its entry function. |
| [EventTask_Terminate](../functions/EventTask_Terminate.md) | `0x1402BA698` | Ends the current event task. |
| [EventTask_WaitFrame](../functions/EventTask_WaitFrame.md) | `0x1402F2C14` | The event system's wait-one-frame primitive: moves on to the next runnable task, refreshes the held-button repeat state, then yields. |
| [EventTasks_Init](../functions/EventTasks_Init.md) | `0x1402EA2F0` | Initialises the first task group: points its task table, variable store and event buffer at their storage. |
| [EventText_FindMessage](../functions/EventText_FindMessage.md) | `0x1402DDBC8` | Finds an event message in memory from its packed 16-bit reference and returns a pointer to the start of its text. |
| [EventText_GetLine](../functions/EventText_GetLine.md) | `0x1401DB0FC` | Returns the text of a dialogue line from the event's current text resource (the loaded scenario text file), or null. |
| [EventText_NextChar](../functions/EventText_NextChar.md) | `0x140221404` | Advances through an event message byte stream by one position, following the stream's back-reference codes. |
| [EventText_ParseChoice](../functions/EventText_ParseChoice.md) | `0x1402F0CF4` | Copies a dialogue line into a text record and finds its choice: whether it has one and on which lines it starts and ends. |
| [EventText_ParseCommands](../functions/EventText_ParseCommands.md) | `0x1401E226C` | Scans an event window's text for command tags (<name>, <name=value>, <name(...)>), records the ones with a meaning for the window and cuts them out of the text. |
| [EventThread_Main](../functions/EventThread_Main.md) | `0x1402F3698` | The body each of the 17 task threads runs (Boot_StartThreads creates them, 'task00'..'task16'): it calls its task's entry function, and calls it again whenever it returns. |
| [EventThread_PumpAudioWhileBusy](../functions/EventThread_PumpAudioWhileBusy.md) | `0x140343564` | Loops, one frame at a time, until the high dword of `qword_141856AB0` (0x141856AB4) is zero; each pass services the audio command queue and hands the baton back to the scheduler. |
| [EventThread_ReturnToEntry](../functions/EventThread_ReturnToEntry.md) | `0x1402F3710` | Restarts the calling event task thread from its saved entry context. |
| [EventThread_Yield](../functions/EventThread_Yield.md) | `0x1402F377C` | Hands control from the calling event task back to the scheduler and sleeps until that task is resumed. |
| [EventUnit_WaitIdle](../functions/EventUnit_WaitIdle.md) | `0x14023577C` | Event opcode 0x29's wait: waits until the unit named by a script reference has finished its current motion or move. |
| [EventUnitBlock_RunTask](../functions/EventUnitBlock_RunTask.md) | `0x140235D38` | The task started by event opcode 0x49: runs the instructions after 0x49 up to 0x4A once, handling the unit opcodes 0x45 and 0x82 and skipping the rest, then ends. |
| [EventUnitMove_Task](../functions/EventUnitMove_Task.md) | `0x1402400C0` | The task started by event opcode 0x3B: moves a unit's three-value vector from its current value to three operand targets over the operand step count, then ends. |
| [EventUnitObject_ApplyId](../functions/EventUnitObject_ApplyId.md) | `0x140136798` | Looks up a 4-byte id in table 87 and applies the matching text to the UI sub-object of the object at [[qword_143CD9DA8+16]+104], closing its panel first. |
| [EventUnitRows_Reset](../functions/EventUnitRows_Reset.md) | `0x140236300` | Resets what an event keeps for each drawing slot: a 7-byte row and two words. |
| [EventUnitStatus_ApplyTask](../functions/EventUnitStatus_ApplyTask.md) | `0x14024189C` | The task started by event opcode 0x92: resolves a unit id, applies a mode-dependent update to the unit's preview row and status bits, runs the unit-end callback, waits the given frames, then ends. |
| [EventUnitStatus_RefreshNode](../functions/EventUnitStatus_RefreshNode.md) | `0x14027294C` | The unit-end callback installed by the 0x92 status paths: finds the unit node for a slot and passes it to sub_1401FAF54, which refreshes that unit's flag words and state. |
| [EventUnitStatus_RunMembers](../functions/EventUnitStatus_RunMembers.md) | `0x1402416C8` | For each unit the reference selects, refreshes its per-unit block from its preview row and runs the unit-end callback for it, then waits 0, 40 or 80 frames; when flag is zero it finishes with the group-end callback... |
| [EventUnitStatus_SetBit](../functions/EventUnitStatus_SetBit.md) | `0x140241BD0` | Adds or removes one status of the unit a script reference names: clears the unit's pending status sets, sets the one bit, and runs Battle_StatusResolve(index, 1) through the scene callback dispatch. |
| [EventVar_Alu](../functions/EventVar_Alu.md) | `0x1402EC038` | The event variable arithmetic unit: applies one operation to the destination variable using either a literal or another variable as the operand, and stores the result back into the packed store. |
| [EventVar_Read](../functions/EventVar_Read.md) | `0x1402E9898` | Reads one event variable by index. |
| [EventVar_ResolveSlot](../functions/EventVar_ResolveSlot.md) | `0x1402EC298` | Maps an event variable index to the address of the dword in the store that holds it. |
| [EventVar_Write](../functions/EventVar_Write.md) | `0x1402E9918` | Writes one event variable by index. |
| [EventViewer_BuildList](../functions/EventViewer_BuildList.md) | `0x1402D1FD8` | Builds the list of replayable story events: for each of 78 positions, one event variable decides whether the entry is listed. |
| [EventViewer_EntryPage](../functions/EventViewer_EntryPage.md) | `0x1402D2578` | The page of one replayable story event (page kind 30): shows the entry's text and, on the confirm, replays the event; on cancel it rebuilds the list. |
| [EventViewer_IsHidden](../functions/EventViewer_IsHidden.md) | `0x1402D1F90` | Says whether an unlock variable of the story event list is hidden: such entries are never listed. |
| [EventViewer_ListInput](../functions/EventViewer_ListInput.md) | `0x1402D22A8` | Input handler of the story event list (page kind 29): confirms an entry, cancels, or scrolls. |
| [EventViewer_OpenEntry](../functions/EventViewer_OpenEntry.md) | `0x1402D2468` | Opens the page of one story event list entry: stores the entry index and sets the entry's text. |
| [EventVoice_PlayTask](../functions/EventVoice_PlayTask.md) | `0x140221488` | The task started by event opcode 0xC2 when the enhanced flag is set: starts a table entry for its id, keeps it in the list while it is present, and stops it when the object or the skip test says so. |
| [EventWindow_BindNodes](../functions/EventWindow_BindNodes.md) | `0x1401398F0` | Fills a node record of the event window from its layout by node name: text components, their text nodes, the option nodes, faces and name boards. |
| [EventWindow_ChoiceInput](../functions/EventWindow_ChoiceInput.md) | `0x140136DB8` | One frame of a waiting choice in the event window: moves the cursor with up / down, takes a hover or a press on an option node, and on confirm reports the answer. |
| [EventWindow_FocusChoiceOption](../functions/EventWindow_FocusChoiceOption.md) | `0x1401365AC` | Gives the input focus to one option node of the event window: the node the pad cursor and the finger point at. |
| [EventWindow_LayoutBalloon](../functions/EventWindow_LayoutBalloon.md) | `0x1401389C4` | Lays out one dialogue balloon of the event window: hides the other text components, plays the layout states, sizes and places the balloon, sets the text, the face and the tail. |
| [EventWindow_OnOptionEvent](../functions/EventWindow_OnOptionEvent.md) | `0x140135D18` | The event agent's handler for its window's option nodes: a focus (hover or pad) or a press on option `option`. |
| [EventWindow_ShowChoiceCursor](../functions/EventWindow_ShowChoiceCursor.md) | `0x140136654` | Shows the finger cursor of the UI over the event window's focused option. |
| [EventWindow_SideRecord](../functions/EventWindow_SideRecord.md) | `0x14013AAC8` | Returns one of the six 152-byte node records of the event window: one per balloon side and window size. |
| [EventWindow_SizeBalloon](../functions/EventWindow_SizeBalloon.md) | `0x14013AB14` | Sets the size of a balloon root and, when the side is anchored, places it from its anchor and scale. |
| [EventWork_RunCommand](../functions/EventWork_RunCommand.md) | `0x14024F5A0` | A command switch over per-slot work records of the event system: save, restore, select, read and commit commands, chosen by a command number. |
| [GameData_ReadSectors](../functions/GameData_ReadSectors.md) | `0x1402F40C4` | The game's general data read entry point, expressed in the original disc layout: it reads a run of 2048-byte sectors of one kind of game file, and sends event scripts (kind 17) to EventScript_LoadFile. |
| [GameData_StartTrackedRead](../functions/GameData_StartTrackedRead.md) | `0x1403434D0` | Waits for any earlier tracked read, records the new request in a status block and starts the sector read. |
| [GameSoundManager_ClearChannel](../functions/GameSoundManager_ClearChannel.md) | `0x1401D7760` | Stops and marks for release every resource on a logical channel across all five layers; for channel 8 also clears the jingle player list. |
| [GameSoundManager_Construct](../functions/GameSoundManager_Construct.md) | `0x1401D61B0` | Constructs the game sound manager: installs its vtables, initialises its embedded lists, transition queue, jingle player and the 5 x 23 channel resource table. |
| [GameSoundManager_FadeChannel](../functions/GameSoundManager_FadeChannel.md) | `0x1401D6F2C` | Applies a volume/fade pair to every resource on all five layers of a logical channel and pushes the values to the SEAD runtime voices. |
| [GameSoundManager_InitBanks](../functions/GameSoundManager_InitBanks.md) | `0x1401D6600` | Loads the two permanent common banks, sets the initial event/battle sound states and makes the manager the owner of the jingle player. |
| [GameSoundManager_IsChannelBusy](../functions/GameSoundManager_IsChannelBusy.md) | `0x1401D7808` | Reports whether any of the five layer slots of a logical channel currently holds a loading or playing resource. |
| [GameSoundManager_IsCuePlaying](../functions/GameSoundManager_IsCuePlaying.md) | `0x1401D6DB0` | Checks whether the layer-0 resource on a channel is active and is playing a given common-bank sound id. |
| [GameSoundManager_SetVolumeSlider](../functions/GameSoundManager_SetVolumeSlider.md) | `0x1401D6E48` | Stores one of the five user volume slider values and applies it to the matching SEAD categories on the SUserConfig layer. |
| [GameSoundManager_StopCue](../functions/GameSoundManager_StopCue.md) | `0x1401D80EC` | Stops a channel's resource and clears its recorded sound id, either unconditionally (sound_id 0) or when the channel currently holds that id. |
| [GameSoundResource_Construct](../functions/GameSoundResource_Construct.md) | `0x1401D5E2C` | Makes the 56-byte resource of one playing sound and opens its bank. |
| [GameSoundResource_OpenBank](../functions/GameSoundResource_OpenBank.md) | `0x1401D5EB0` | Initialises a 56-byte GameSoundResource: stores channel and sound id, opens the named SAB bank resource and runs the first resource step. |
| [GameSoundResource_Release](../functions/GameSoundResource_Release.md) | `0x1401D5F34` | Ends a sound's resource: its sound and its bank are given back. |
| [GameSoundResource_StartCue](../functions/GameSoundResource_StartCue.md) | `0x1401D736C` | Replaces the layer-0 resource on a channel with a new common-bank cue and links it into the manager's active resource list. |
| [GameSoundResource_Step](../functions/GameSoundResource_Step.md) | `0x1401D5FA4` | Per-frame step of a game sound resource: waits for its bank, starts its cue and releases it when it ends. |
| [IdRemap_Lookup](../functions/IdRemap_Lookup.md) | `0x1402BA9C8` | Remaps an id above 0xA7 through the 406-row table `g_IdRemapPairs` (7 pairs of two dwords per row, 56 bytes); returns the replacement, or the id itself when it is not in the table. |
| [Jingle_Play](../functions/Jingle_Play.md) | `0x1401D964C` | Plays a jingle: records its sound id in the playing list and starts the sound entry. |
| [Jingle_Stop](../functions/Jingle_Stop.md) | `0x1401D7F4C` | Stops a jingle: removes its entries from the playing list and sets its sound entry state. |
| [JingleMap_Build](../functions/JingleMap_Build.md) | `0x1401D93FC` | Builds the map from music track numbers to Jingle ids, so that a track that is a jingle plays the jingle. |
| [MessageGroup_Clear](../functions/MessageGroup_Clear.md) | `0x1401DF028` | Empties the groups of dialogue lines. |
| [MessageGroup_FindByLine](../functions/MessageGroup_FindByLine.md) | `0x1401DF084` | The group of dialogue lines that share one balloon, by any of its lines. |
| [MessageGroup_ReadScript](../functions/MessageGroup_ReadScript.md) | `0x1401DEC14` | Reads an event script from start to end before it runs and makes the groups of dialogue lines that share one balloon. |
| [MessageWindow_GetStateNames](../functions/MessageWindow_GetStateNames.md) | `0x14013AD68` | Resolves a MessageWindowAnimationType row to the two state-name strings it holds. |
| [MessageWindow_PlayTalkAnimation](../functions/MessageWindow_PlayTalkAnimation.md) | `0x14013946C` | Starts the speaker's talking animation on the message window's face part and applies the animation row's speed. |
| [MessageWindow_StateA_IsPlaying](../functions/MessageWindow_StateA_IsPlaying.md) | `0x140138774` | Returns whether the show state named by the animation row (row +4) is still playing on the message window. |
| [MessageWindow_StateB_IsPlaying](../functions/MessageWindow_StateB_IsPlaying.md) | `0x14013889C` | Returns whether the hide state named by the animation row (row +8) is still playing on the message window. |
| [MessageWindow_SwitchAnimationState](../functions/MessageWindow_SwitchAnimationState.md) | `0x140138084` | Stops one of the two animation states a MessageWindowAnimationType row names and plays the other: the show state or the hide state of the message window. |
| [MessageWindowAnimation_DurationFrames](../functions/MessageWindowAnimation_DurationFrames.md) | `0x14013624C` | Returns the length of a message window's show / hide animation, in frames, from the MessageWindowAnimationType row of the window's animation key. |
| [MessageWindowAnimation_ForceDrawFlag](../functions/MessageWindowAnimation_ForceDrawFlag.md) | `0x1401362F8` | Returns whether the animation row asks the text loop to flush the render queue before the next text step. |
| [MovieSubtitles_Caption](../functions/MovieSubtitles_Caption.md) | `0x140181914` | Shows or hides the situation caption of a movie. |
| [MovieSubtitles_ReadEntry](../functions/MovieSubtitles_ReadEntry.md) | `0x1401814A4` | Reads one entry of the movie subtitle table into the player's record. |
| [MovieSubtitles_Step](../functions/MovieSubtitles_Step.md) | `0x1401810F4` | The per-frame step of the movie subtitle player: starts every subtitle entry whose time has come and reacts to the fields that changed. |
| [Music_StartSceneTracks](../functions/Music_StartSceneTracks.md) | `0x140234990` | Starts a scene's music: resets the event slots, loads the two tracks into music slots 1 and 2, then starts slot 1. |
| [MusicSlot_FetchRecord](../functions/MusicSlot_FetchRecord.md) | `0x1402B1F08` | Activates an event sound slot: loads its sound id and the three record dwords into the music state. |
| [NewGame_GiveStartItemsUnlessPlus](../functions/NewGame_GiveStartItemsUnlessPlus.md) | `0x1402842CC` | Gives a new game its starting items, unless the game is a New Game+ (situation flag 19 set), which keeps the inventory it carried over. |
| [OpeningCredit_End](../functions/OpeningCredit_End.md) | `0x1401C1124` | Ends the opening-credit entry started for a key: stops one state and plays another on each of its nodes. |
| [OpeningCredit_Start](../functions/OpeningCredit_Start.md) | `0x1401C06F8` | Starts the opening-credit entries of a UIOpCredit key. |
| [PanzerText_Open](../functions/PanzerText_Open.md) | `0x1401DA7A4` | Reuses or creates a 72-byte text resource and opens the file named by a ScionFiles row. |
| [Party_RebuildFromBattleEntry](../functions/Party_RebuildFromBattleEntry.md) | `0x1402841D0` | Replaces the whole party roster with the units of a battle entry: every roster record is emptied, then up to 16 units are built from the entry's unit rows. |
| [RandomSound_SelectTakes](../functions/RandomSound_SelectTakes.md) | `0x14053EDF0` | Start function of a Sound of kind 2: chooses which of its takes will play. |
| [SaveData_FindRamzaRecord](../functions/SaveData_FindRamzaRecord.md) | `0x140344794` | Returns the index of Ramza's save record: the first used record whose character byte is 1, 2 or 3. |
| [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md) | `0x1402FB7C8` | At a scene start, applies the scenario setup record of the scene's event to the scene variables and rebuilds the per-event word table; in the mid-event refresh it only re-reads two scene bytes through the event's link. |
| [ScenarioText_FindLoaded](../functions/ScenarioText_FindLoaded.md) | `0x1401DB1E0` | Looks for an already loaded text resource of a ScenarioId row. |
| [ScenarioText_Load](../functions/ScenarioText_Load.md) | `0x1401DAF78` | Makes the dialogue text of a ScenarioId row current, opening the file when it is not loaded. |
| [ScenarioText_LoadForEvent](../functions/ScenarioText_LoadForEvent.md) | `0x1401DAE20` | Loads the dialogue text file(s) of an event before its script runs (EventScript_LoadIntoBuffer calls it when g_ShopModeGate is 1). |
| [ScenarioText_ReleaseAll](../functions/ScenarioText_ReleaseAll.md) | `0x1401DB06C` | Releases every loaded scenario text resource and clears the list. |
| [Scene_StartMusic](../functions/Scene_StartMusic.md) | `0x1402FC484` | At a scene start, keeps the running music when the scene's track is the one already playing, otherwise starts the scene's tracks. |
| [SceneCallback_Dispatch](../functions/SceneCallback_Dispatch.md) | `0x1402F7D1C` | Calls the callback in the global function pointer `qword_140D40940` for modes 0 to 5. |
| [SceneEnd_Apply](../functions/SceneEnd_Apply.md) | `0x14020DAEC` | Acts on the answer of EventScript_SkipTick when a scene's scripts have ended: starts what follows the event. |
| [SceneGroup_ResolveId](../functions/SceneGroup_ResolveId.md) | `0x140240888` | Reads an operand id and decides whether it names one unit or a group: ids 1 to 255 are resolved to a unit id, and ids 0 and 256 and up select a group mode for SceneUnit_TestGroupMember. |
| [SceneGroup_SetFlag04](../functions/SceneGroup_SetFlag04.md) | `0x140241F54` | The shared body of opcodes 0x6C and 0x6D: sets or clears bit 0x04 of byte +143 of each unit selected by the operand. |
| [SceneMsgTask_Run](../functions/SceneMsgTask_Run.md) | `0x140231D7C` | Scene task that reads the current scene's message word and dispatches a message descriptor built from it. |
| [SceneObject_FindBySlot](../functions/SceneObject_FindBySlot.md) | `0x140260A98` | Finds the object list node for a slot number. |
| [SceneObject_SnapFieldBands](../functions/SceneObject_SnapFieldBands.md) | `0x140272B6C` | Walks the linked list at qword_140D3A410 and sets a 16-bit field of each entry from that entry's low 12 bits of another field; EventScript_Run calls it at the start of the 0xE3 transition path. |
| [ScenePad_UpdateRepeat](../functions/ScenePad_UpdateRepeat.md) | `0x14023970C` | Updates the held-button repeat for the second task table. |
| [ScenePlacement_WriteGroup](../functions/ScenePlacement_WriteGroup.md) | `0x140241FF0` | Writes a 7-byte placement record for each unit of a unit or group that passes the group test against the 21 keys, each record headed from a cell position given by the operands. |
| [ScenePlacement_WritePair](../functions/ScenePlacement_WritePair.md) | `0x140240D5C` | Writes 7-byte placement records for a pair of units: the second unit for each valid, different unit that passes the group test, and the first unit too when flag is 0, with headings computed from the two units'... |
| [ScenePreview_ClaimForUnit](../functions/ScenePreview_ClaimForUnit.md) | `0x1402731E8` | For one unit: sets its state words at +0x0E and +0x1F8 to 1, which makes the unit drawn, and puts its battle record on the field. |
| [ScenePreview_FindEntry](../functions/ScenePreview_FindEntry.md) | `0x14027260C` | Finds a preview-unit record by a one-byte key and reports how it was found through the status pointer. |
| [ScenePreview_IndexOfSlot](../functions/ScenePreview_IndexOfSlot.md) | `0x140273064` | Returns the preview index of the object in a slot: byte +444 of the object's preview data, or -1 when the slot has no object or no preview data. |
| [ScenePreview_ShowEntry](../functions/ScenePreview_ShowEntry.md) | `0x14027313C` | Shows the preview-table entry for a slot: clears the preview globals, claims the entry and queues a draw entry built from the record's fields. |
| [ScenePreview_SlotOfIndex](../functions/ScenePreview_SlotOfIndex.md) | `0x140273090` | The reverse of ScenePreview_IndexOfSlot: finds the object whose preview index is the given value and returns its slot number. |
| [SceneState_Reset](../functions/SceneState_Reset.md) | `0x1402D3918` | Resets the shared scene state before a legacy scene and installs its menu node arrays. |
| [SceneTask_FindFree](../functions/SceneTask_FindFree.md) | `0x1402424DC` | Finds a free slot in the second task table for a task that the caller is about to start with SceneTask_Start. |
| [SceneTask_FindTag](../functions/SceneTask_FindTag.md) | `0x140242588` | Finds a running task in the second table by its tag. |
| [SceneTask_Start](../functions/SceneTask_Start.md) | `0x1402F7DE4` | Starts a task in the second task table: resets the slot's block, marks it runnable and records its entry function so its thread begins there. |
| [SceneTask_Terminate](../functions/SceneTask_Terminate.md) | `0x1402F7EC8` | Ends the current task in the second task table; the error trap and the normal exit for scene and event-script tasks. |
| [SceneTask_WaitEnded](../functions/SceneTask_WaitEnded.md) | `0x1402F7F4C` | Waits until a task of the second task table has ended. |
| [SceneTask_WaitFrame](../functions/SceneTask_WaitFrame.md) | `0x1402F7CAC` | The wait-one-frame primitive for the second task table; over 100 routines call it to wait. |
| [SceneTasks_Init](../functions/SceneTasks_Init.md) | `0x140235F1C` | Initialises the second task group: clears its task table and points its table, variable store and event buffer at their storage. |
| [SceneTransition_CheckTables](../functions/SceneTransition_CheckTables.md) | `0x1402391C4` | Runs a transition check over the scene group tables and, in one case, writes scene variable 39; the value it returns is not used by its caller in EventScript_Run. |
| [SceneUnit_AddPosition](../functions/SceneUnit_AddPosition.md) | `0x140272F04` | Adds a three-word delta to the position words of the unit node for a slot. |
| [SceneUnit_ApplyFlagRow](../functions/SceneUnit_ApplyFlagRow.md) | `0x140240C9C` | Sets or clears a flag on one unit, writes its 7-byte row when the slot is 0 to 20, and calls two scene helpers with the slot and operand values. |
| [SceneUnit_ApplyModeAndAction](../functions/SceneUnit_ApplyModeAndAction.md) | `0x140241DF8` | Applies a mode byte to the flag byte of each unit that an id names, then passes an action code to the state helper, and waits for frames when the code is 83, 84 or 85. |
| [SceneUnit_BuildPalette](../functions/SceneUnit_BuildPalette.md) | `0x14026C858` | The body of opcode 0xA8: when the unit exists, builds 16 packed 15-bit words from the table 302 row selected by the unit's byte +343 and passes them to `sub_1402F7594` with the index 3. |
| [SceneUnit_BuildPoint](../functions/SceneUnit_BuildPoint.md) | `0x140272BD0` | Builds the three-word world point (x, height, z) of a unit from its live record. |
| [SceneUnit_CallbackSend19](../functions/SceneUnit_CallbackSend19.md) | `0x140273810` | The callback that opcode 0x98 installs in the global qword_140D40940: for one unit key it sends the value 0x13 to the unit's sub-record and returns whether the unit exists. |
| [SceneUnit_CopyField4C](../functions/SceneUnit_CopyField4C.md) | `0x14022697C` | Copies three 16-bit words from a unit node into a caller buffer, used by the opcode 0x53 and 0x69 bodies. |
| [SceneUnit_MeasureRange](../functions/SceneUnit_MeasureRange.md) | `0x1403130C4` | The callback that opcode 0x87 installs in the global qword_140D40940: it measures a scaled distance from a source unit to a target unit, or to a fixed three-word point when no target unit has a preview index, and... |
| [SceneUnit_Oscillate120](../functions/SceneUnit_Oscillate120.md) | `0x140240A78` | Runs a 120-frame sequence on one unit: a callback, a helper call, two SceneUnit_ResetAndQueue4 calls with +31 and then -31, waits of 10, 50 and 60 frames, and a final clear of two bytes of the unit's preview record. |
| [SceneUnit_ReleasePartner](../functions/SceneUnit_ReleasePartner.md) | `0x1401FB398` | When the unit node's low status bits equal 1, clears the unit's and its partner's status fields and calls the release routine for both. |
| [SceneUnit_ResetAndQueue4](../functions/SceneUnit_ResetAndQueue4.md) | `0x140270864` | Resets a unit's state bytes and words and queues an action (code 4) with the given values through sub_1402F7C20. |
| [SceneUnit_ResetFields](../functions/SceneUnit_ResetFields.md) | `0x140272E98` | Resets the state fields of one unit node and calls the partner release routine on it. |
| [SceneUnit_RunPlacement](../functions/SceneUnit_RunPlacement.md) | `0x140269074` | Runs the placement setup for one scene object record, using the record's bytes 8 to 11 to choose a table entry and a position table. |
| [SceneUnit_SetFlag12C](../functions/SceneUnit_SetFlag12C.md) | `0x14026CA00` | The body of opcode 0xA9: clears bit 0x40 of the unit's byte +0x12C (300) and sets it again to bit 0 of byte +8 of the table 305 row selected by the unit's byte +345, when that row exists. |
| [SceneUnit_SetFlag156](../functions/SceneUnit_SetFlag156.md) | `0x14027322C` | Marks a unit's flag byte at +0x156 as set (0 during event 54) and clears two of its state words. |
| [SceneUnit_TestGroupMember](../functions/SceneUnit_TestGroupMember.md) | `0x1402408F0` | Tests whether the unit in drawing slot 'key' (0 to 20 in the callers' loops) is a member of the group selected by *groupMode. |
| [SceneUnit_UpdateNearFlag](../functions/SceneUnit_UpdateNearFlag.md) | `0x140273838` | Sets or clears one flag byte of a unit node by comparing the ground heights of the two levels under it (sub_140262808), only when the global mode dword_140782A94 equals 386. |
| [SceneUnit_ZeroPosAndReset](../functions/SceneUnit_ZeroPosAndReset.md) | `0x1402356B0` | Zeroes the three position words of the unit named by its operands and then calls the unit reset routine on it, with one preview-table byte set to 6 for the duration of that call. |
| [SceneVar_Alu](../functions/SceneVar_Alu.md) | `0x140242700` | The second task group's event variable arithmetic unit. |
| [SceneVar_Read](../functions/SceneVar_Read.md) | `0x1402332D8` | Reads one event variable by index through the second task group's copy of the variable system. |
| [SceneVar_ResolveSlot](../functions/SceneVar_ResolveSlot.md) | `0x140242984` | Maps an event variable index to the address of its dword in the second task group's variable store. |
| [SceneVar_Write](../functions/SceneVar_Write.md) | `0x140233368` | Writes one event variable by index through the second task group's copy of the variable system. |
| [ScreenTaskSet_Run](../functions/ScreenTaskSet_Run.md) | `0x1402E9FBC` | Keeps the window tasks of one legacy screen set running; never returns. |
| [ScreenTaskSet_Start](../functions/ScreenTaskSet_Start.md) | `0x1402E9EA4` | Starts a set of screen tasks on the event task table: the twin of BattleAction_StartScript. |
| [SeadCategory_ApplyVolume](../functions/SeadCategory_ApplyVolume.md) | `0x14052D160` | Sets the volume and fade of one category layer, mapping config layer ids and the two built-in layers to the category's 48-byte layer slots. |
| [SeadCategory_LoadOne](../functions/SeadCategory_LoadOne.md) | `0x14052C570` | Initialises one runtime category from a config ctgr record: id, parent, voice limit, name, and allocates its per-layer state stacks. |
| [SeadConfig_LoadCategories](../functions/SeadConfig_LoadCategories.md) | `0x1404F9E50` | Reads the ctgr chunk of sead.config into an array of 268-byte runtime categories with id, name, parent id and hierarchy depth. |
| [SeadConfig_LoadCategoryLayers](../functions/SeadConfig_LoadCategoryLayers.md) | `0x1404FA270` | Reads the ctgl chunk of sead.config into 260-byte runtime category-layer records (id and name). |
| [SettlementAction_CloseRoad](../functions/SettlementAction_CloseRoad.md) | `0x140344600` | Settlement condition opcode 33: the action 'close a road between two towns'. |
| [SettlementAction_MoveCursor](../functions/SettlementAction_MoveCursor.md) | `0x140344688` | Settlement condition opcode 36: the action 'move the map cursor to a town'. |
| [SettlementAction_Op30](../functions/SettlementAction_Op30.md) | `0x140344538` | Settlement condition opcode 30: the action 'start a battle from a town menu row' (three arguments). |
| [SettlementAction_Op31](../functions/SettlementAction_Op31.md) | `0x140344584` | Settlement condition opcode 31: the action 'write an event variable'. |
| [SettlementAction_OpenBase](../functions/SettlementAction_OpenBase.md) | `0x140344640` | Settlement condition opcode 34: the action 'open the base screen of a town'. |
| [SettlementAction_OpenBaseAlt](../functions/SettlementAction_OpenBaseAlt.md) | `0x140344664` | Settlement condition opcode 35: as opcode 34 with another result bit. |
| [SettlementAction_OpenRoad](../functions/SettlementAction_OpenRoad.md) | `0x1403445C0` | Settlement condition opcode 32: the action 'open a road between two towns'. |
| [SettlementAction_SetRoadMarker](../functions/SettlementAction_SetRoadMarker.md) | `0x14034494C` | Settlement condition opcode 43: fails while the map agent is busy; else an action with one argument. |
| [SettlementAction_ShowMessage](../functions/SettlementAction_ShowMessage.md) | `0x14034450C` | Settlement condition opcode 29: the action 'show a world-menu message'. |
| [SettlementAction_StartEvent](../functions/SettlementAction_StartEvent.md) | `0x1403443FC` | Settlement condition opcode 25: the action 'start an event'. |
| [SettlementAction_StoreVarPairs](../functions/SettlementAction_StoreVarPairs.md) | `0x140344438` | Settlement condition opcode 26: stores four (value, argument) pairs as action arguments. |
| [SettlementAction_WriteVarNow](../functions/SettlementAction_WriteVarNow.md) | `0x1403444DC` | Settlement condition opcode 28: writes an event variable at once and lets the walk go on. |
| [SettlementCond_DateAtLeast](../functions/SettlementCond_DateAtLeast.md) | `0x140344298` | Settlement condition opcode 16: fails while today's date is before a given month and day. |
| [SettlementCond_DateAtMost](../functions/SettlementCond_DateAtMost.md) | `0x14034433C` | Settlement condition opcode 17: fails once today's date is after a given month and day. |
| [SettlementCond_GilAtLeast](../functions/SettlementCond_GilAtLeast.md) | `0x140344210` | Settlement condition opcode 14: fails unless the party has at least 10 x n gil. |
| [SettlementCond_GilAtMost](../functions/SettlementCond_GilAtMost.md) | `0x140344254` | Settlement condition opcode 15: fails unless the party has at most 10 x n gil. |
| [SettlementCond_PartyHasCharacter](../functions/SettlementCond_PartyHasCharacter.md) | `0x140344134` | Settlement condition opcode 4: the entry fails unless a character is in the party. |
| [SettlementCond_RamzaBraveAtLeast](../functions/SettlementCond_RamzaBraveAtLeast.md) | `0x14034473C` | Settlement condition opcode 37: fails unless Ramza's saved Brave is at least a value. |
| [SettlementCond_RamzaBraveAtMost](../functions/SettlementCond_RamzaBraveAtMost.md) | `0x1403447CC` | Settlement condition opcode 38: fails unless Ramza's saved Brave is at most a value. |
| [SettlementCond_RamzaFaithAtLeast](../functions/SettlementCond_RamzaFaithAtLeast.md) | `0x140344824` | Settlement condition opcode 39: fails unless Ramza's saved Faith is at least a value. |
| [SettlementCond_RamzaFaithAtMost](../functions/SettlementCond_RamzaFaithAtMost.md) | `0x14034487C` | Settlement condition opcode 40: fails unless Ramza's saved Faith is at most a value. |
| [SettlementCond_ReadDateArgs](../functions/SettlementCond_ReadDateArgs.md) | `0x1403442D8` | Reads the (month, day) argument words of a settlement date test and today's month and day. |
| [SettlementCond_SituationMet](../functions/SettlementCond_SituationMet.md) | `0x1403448D4` | Settlement condition opcode 41: the entry fails unless a UserSituation key is met. |
| [SettlementCond_Skip1](../functions/SettlementCond_Skip1.md) | `0x14034403C` | Settlement condition opcodes 12, 13, 20 and 21: steps over one argument word and tests nothing. |
| [SettlementCond_Skip2](../functions/SettlementCond_Skip2.md) | `0x140344044` | Settlement condition opcodes 5 to 11 and 27: steps over two argument words and tests nothing. |
| [SettlementCond_Skip3](../functions/SettlementCond_Skip3.md) | `0x140344050` | Settlement condition opcode 23: steps over three argument words and tests nothing. |
| [SettlementCond_Skip4](../functions/SettlementCond_Skip4.md) | `0x14034405C` | Settlement condition opcode 24: steps over four argument words and tests nothing. |
| [SettlementCond_TownNotMarked](../functions/SettlementCond_TownNotMarked.md) | `0x140344910` | Settlement condition opcode 42: the entry fails when a town is marked. |
| [SettlementCond_Var98AtLeast](../functions/SettlementCond_Var98AtLeast.md) | `0x14034437C` | Settlement condition opcode 18: fails unless event variable 98 is at least a value. |
| [SettlementCond_Var98AtMost](../functions/SettlementCond_Var98AtMost.md) | `0x1403443BC` | Settlement condition opcode 19: fails unless event variable 98 is at most a value. |
| [SettlementCond_VarAtLeast](../functions/SettlementCond_VarAtLeast.md) | `0x1403440AC` | Settlement condition opcode 2: fails unless an event variable is at least a value. |
| [SettlementCond_VarAtMost](../functions/SettlementCond_VarAtMost.md) | `0x1403440F0` | Settlement condition opcode 3: fails unless an event variable is at most a value. |
| [SettlementCond_VarNotEqual](../functions/SettlementCond_VarNotEqual.md) | `0x140344068` | Settlement condition opcode 1: the entry fails unless an event variable has a value. |
| [SettlementEvent_EvaluateConditions](../functions/SettlementEvent_EvaluateConditions.md) | `0x140343AF8` | Evaluates the condition lists of one row of the settlement event data table (table 199) and reports whether the settlement's event may start. |
| [SituationCaption_Step](../functions/SituationCaption_Step.md) | `0x14013B7C4` | Counts a situation caption's showing time and hides the caption when it is over. |
| [Sound_CreateFromBank](../functions/Sound_CreateFromBank.md) | `0x14050A470` | Builds the driver's Sound object for one sound of a loaded bank and starts it. |
| [Sound_GetOutputBuses](../functions/Sound_GetOutputBuses.md) | `0x140541D10` | Lists the mixer buses one voice plays into, each with its volume. |
| [SoundBank_HasSound](../functions/SoundBank_HasSound.md) | `0x1404F6AA0` | Tells whether a loaded sound bank can play a sound number. |
| [SoundBank_ReadSoundPreset](../functions/SoundBank_ReadSoundPreset.md) | `0x1404FD7E0` | Copies one SabFile::Sound header into the driver sound preset used to start playback. |
| [SoundBase_AddSequence](../functions/SoundBase_AddSequence.md) | `0x140504640` | Creates the runtime sequence object for one SabFile::Sequence and refreshes the SoundBase's sequence/track state. |
| [SoundBase_LoadSequences](../functions/SoundBase_LoadSequences.md) | `0x14053EC60` | Loads the SoundSequenceInfo entries listed in the sound's selected-index array (sound+1560..1688) into the runtime sequence list. |
| [SoundBase_StartTrack](../functions/SoundBase_StartTrack.md) | `0x14053AF10` | Starts a material track for one sequence track entry: resolves the Track from the trk chunk, builds its material track and applies the SoundBase's ZeroOne parameters. |
| [SoundCue_Play](../functions/SoundCue_Play.md) | `0x1402BAA30` | Plays a sound cue on the first free sound channel of 13..19: remaps the cue with IdRemap_Lookup, drops it when the result is above 0x2B1, and returns the channel used or -1. |
| [SoundMacro_RunCommands](../functions/SoundMacro_RunCommands.md) | `0x140530A00` | Interpreter of the driver's macro commands: tests on other playing sounds and changes of volume, pitch and category settings. |
| [SoundMacro_RunForSlot](../functions/SoundMacro_RunForSlot.md) | `0x140533E10` | Runs the driver macro a Sound names for one moment of its life. |
| [SoundSequence_RunCommands](../functions/SoundSequence_RunCommands.md) | `0x14053B7F0` | Runs the commands of one playing Sequence: starts and stops its Track, waits, repeats and waits for values. |
| [SoundTrack_RunCommands](../functions/SoundTrack_RunCommands.md) | `0x14058C570` | Runs the commands of one playing Track: the moves of its volume, pitch and panning. |
| [SoundVoice_FillBuffers](../functions/SoundVoice_FillBuffers.md) | `0x1405421F0` | Keeps a playing voice supplied: hands the mixer the next piece of the Material's audio until two pieces wait. |
| [SoundVoice_Start](../functions/SoundVoice_Start.md) | `0x140542CE0` | Prepares one voice to play a Material: opens its stream by codec, jumps to the start time, and creates the mixer's source voice with the buses. |
| [sub_1401D80A8](../functions/sub_1401D80A8.md) | `0x1401D80A8` | GameSoundManager_PlayCue: plays one common-bank sound id on a game channel by creating its GameSoundResource and recording the id in the per-channel array. |
| [sub_1401D9174](../functions/sub_1401D9174.md) | `0x1401D9174` | Starts a background music transition: looks the transition up in the BGMTransition table and binds the music id of the sound entry it names to slot 1. |
| [sub_1401DEC14](../functions/sub_1401DEC14.md) | `0x1401DEC14` | Walks the inline text of an event instruction: it steps byte by byte, handles the three control codes it knows, measures each text run and advances to the next instruction. |
| [sub_1401DF120](../functions/sub_1401DF120.md) | `0x1401DF120` | Answers whether a text needs two or more lines at a given width: it decodes the text, measures it and divides the measurement by the width. |
| [sub_1401EA2F0](../functions/sub_1401EA2F0.md) | `0x1401EA2F0` | The objective camera tour of a battle: visits each unit marked as an objective target, an attack target or a boss, holding the camera on it for 120 frames with a sound. |
| [sub_1402BAB78](../functions/sub_1402BAB78.md) | `0x1402BAB78` | Applies the pending music request: starts the requested track, stops the current one, and runs the pending fade. |
| [sub_1402DF374](../functions/sub_1402DF374.md) | `0x1402DF374` | Builds and runs an event message scene: it resolves the message text, places the speaking units and their sprites, and waits frame by frame until the message ends. |
| [sub_1402F2500](../functions/sub_1402F2500.md) | `0x1402F2500` | Records the music sound id a command script asked for: frees the old slot, binds the id to a slot and stores the id with the slot in the 16-bit word of the command state. |
| [sub_1402F2C70](../functions/sub_1402F2C70.md) | `0x1402F2C70` | Dispatches one of the six scene text commands: the command number picks a branch and the branch forwards the remaining arguments to the handler whose address sits in the slot at 0x14184B3B0. |
| [sub_1402F8684](../functions/sub_1402F8684.md) | `0x1402F8684` | Scene task that carries out one scripted scene instruction: it registers a task record, waits frames, and builds the sprites and text the instruction asks for. |
| [sub_140300768](../functions/sub_140300768.md) | `0x140300768` | Event unit-block task that paints one scene unit: it reads the shape byte of the unit's job row and drives the sprite and text setup. |
| [sub_140300D74](../functions/sub_140300D74.md) | `0x140300D74` | Second event unit-block painter: the same job-row read as sub_140300768 plus sector reads from the game data files. |
| [sub_1403015A4](../functions/sub_1403015A4.md) | `0x1403015A4` | Builds an event or message record from a text id, choosing a different id range depending on the text id's kind. |
| [sub_140301ED8](../functions/sub_140301ED8.md) | `0x140301ED8` | Builds the text of an event message. |
| [sub_140338A28](../functions/sub_140338A28.md) | `0x140338A28` | Second scene-instruction task of the same family as sub_1402F8684: it registers a task slot, runs a frame loop and builds sprites and text. |
| [sub_14033F8C0](../functions/sub_14033F8C0.md) | `0x14033F8C0` | Event task that opens a UI panel: it drops the pending input bit, reads the panel selector and starts the panel task with a fixed text id. |
| [sub_14033FDAC](../functions/sub_14033FDAC.md) | `0x14033FDAC` | Pushes one entry (a kind and a 32-bit parameter) onto the 16-entry audio command queue, draining the queue first when it is full. |
| [sub_14033FE00](../functions/sub_14033FE00.md) | `0x14033FE00` | Services the 16-entry audio command queue: takes the oldest entry and carries out its kind (play music, release a slot, fades and waits). |
| [sub_14034004C](../functions/sub_14034004C.md) | `0x14034004C` | Pushes a 'play this music' command onto the audio command queue. |
| [sub_1403456D4](../functions/sub_1403456D4.md) | `0x1403456D4` | Event task that runs a scripted message window: it resolves the message, waits for the player's input and writes the outcome to the event variables. |
| [sub_140371550](../functions/sub_140371550.md) | `0x140371550` | Paints a three-cell text line: it resolves a message through the text table and writes the three u16 cells at 0x14078D9C0. |
| [sub_140372F9C](../functions/sub_140372F9C.md) | `0x140372F9C` | Runs one pass of a script: it walks the instruction stream, calls EventCmd_Run for each command and advances the cursor. |
| [sub_140373BB0](../functions/sub_140373BB0.md) | `0x140373BB0` | Builds the 0x8800 text row used by the script layer: it writes the row's cells and hands them to the layout helpers. |
| [sub_140373DE8](../functions/sub_140373DE8.md) | `0x140373DE8` | Second builder for the 0x8800 text row: it computes the ids and passes them to the text dispatcher sub_1402F2C70. |
| [sub_140375AD0](../functions/sub_140375AD0.md) | `0x140375AD0` | Builds the second tavern list: 64 positions, each with a four-bit progress variable; a position with a nonzero variable gets an entry. |
| [sub_140375CD0](../functions/sub_140375CD0.md) | `0x140375CD0` | Input handler of the second tavern list (page kind 31): confirm opens the entry's page, cancel goes back. |
| [sub_140375E7C](../functions/sub_140375E7C.md) | `0x140375E7C` | Opens the page of one entry of the second tavern list: loads the data block of the entry's group of 16 positions and starts page kind 32. |
| [sub_140376040](../functions/sub_140376040.md) | `0x140376040` | Page of one entry of the second tavern list (page kind 32): portrait, profile text and a counter of how often the position's date has passed. |
| [sub_14037D4BC](../functions/sub_14037D4BC.md) | `0x14037D4BC` | Builds a 0xC800 text row: it writes the row descriptor and calls the layout helpers for the cells. |
| [sub_14037E1E8](../functions/sub_14037E1E8.md) | `0x14037E1E8` | Opening-sequence step that builds a 0xB800 text row and advances the opening script. |
| [sub_1403980AC](../functions/sub_1403980AC.md) | `0x1403980AC` | Third scene-instruction task of the sub_1402F8684 family: it registers a task slot, runs a frame loop and builds sprites and text. |
| [sub_14039DA58](../functions/sub_14039DA58.md) | `0x14039DA58` | Advances the calendar held in event variables 0x67 (year), 0x2E (month) and 0x2F (day) by a number of days and updates the 64 date-keyed bytes and records beside it. |
| [SubtitlesTimeline_Play](../functions/SubtitlesTimeline_Play.md) | `0x1401817A4` | Plays one step of the subtitle timeline on a subtitle component: optionally clears the text, then plays the state the row names. |
| [SubtitlesTimeline_SetText](../functions/SubtitlesTimeline_SetText.md) | `0x1401816FC` | Sets the text of the subtitle component a UISubtitlesTimeline row names. |
| [Tavern_HasNewEntries](../functions/Tavern_HasNewEntries.md) | `0x140344B68` | Opens a town's menu (Outfitter, Tavern, Warriors' Guild, Poachers' Den), with the marks for what is new in each. |
| [Tavern_Leave](../functions/Tavern_Leave.md) | `0x1402D50E4` | Closes the tavern and brings the town menu back. |
| [Tavern_Open](../functions/Tavern_Open.md) | `0x1402D4A3C` | Opens the tavern from the town: the screen, its music, the greeting and the top page's input step. |
| [Tavern_Say](../functions/Tavern_Say.md) | `0x1402D541C` | Shows the tavernmaster's line, or puts it away. |
| [TavernMenu_BuildItems](../functions/TavernMenu_BuildItems.md) | `0x1402D4C60` | Builds the item list and the window of the old tavern menu. |
| [TavernMenu_OnCommand](../functions/TavernMenu_OnCommand.md) | `0x14019D548` | I: the tavern screens' command handler: marks a rumour or an errand as read, takes a quest rumour, and forwards the other commands of the tavern pages. |
| [TavernRumour_IsAvailable](../functions/TavernRumour_IsAvailable.md) | `0x14036F53C` | Answers whether rumour `id` may be listed in the tavern of `town`. |
| [TavernRumour_NotifyNew](../functions/TavernRumour_NotifyNew.md) | `0x14036F440` | Counts the rumours a town the player knows has begun to tell and queues the message about them. |
| [TavernRumours_BuildList](../functions/TavernRumours_BuildList.md) | `0x14036EE50` | Builds the tavern's Rumors list: walks rumour ids 0..63, keeps the ones the current town may show, and pushes each into the list widget with its new marker. |
| [Town_CountsForNotices](../functions/Town_CountsForNotices.md) | `0x1401DF5B4` | Whether what is new at a town (stock, rumours, errands) is told to the player. |
| [Town_IsMarked](../functions/Town_IsMarked.md) | `0x1401DF4F0` | Tells whether a town carries the 'marked' state that settlement opcode 42 tests. |
| [Town_SetMarked](../functions/Town_SetMarked.md) | `0x1401DF558` | Puts a place on the world map or takes it off: the writer beside Town_IsMarked. |
| [UIAddonFFTOEvent_vfunc_2](../functions/UIAddonFFTOEvent_vfunc_2.md) | `0x140137B80` | The event window's UI event handler: hides and shows its balloons, and passes its option nodes' focus and press events to the event agent. |
| [UnitVoice_PlayForUnit](../functions/UnitVoice_PlayForUnit.md) | `0x1401D7874` | Plays a voice line of a given kind for a unit: the voice pattern comes from the unit's job and name number, and the request goes to the unit voice player. |
| [UnitVoice_Request](../functions/UnitVoice_Request.md) | `0x1401D861C` | Asks for a unit voice line (a menu or deployment cue) of a voice pattern: rolls its chance, picks the cue and starts or queues it on the pattern's voice object. |
| [UnitVoiceEntry_Create](../functions/UnitVoiceEntry_Create.md) | `0x1401D9AE0` | Builds a unit voice entry for a pattern and links it into the unit voice list. |
| [UnitVoiceEntry_Destroy](../functions/UnitVoiceEntry_Destroy.md) | `0x1401D8170` | Destructor of a unit voice entry: stops and releases its playing handles and releases the voice bank resource. |
| [UnitVoiceEntry_Play](../functions/UnitVoiceEntry_Play.md) | `0x1401D8500` | Plays a cue on a unit voice entry at once when its bank is ready and the delay is spent; otherwise parks the cue. |
| [UnitVoiceEntry_Update](../functions/UnitVoiceEntry_Update.md) | `0x1401D8308` | Per-frame step of a unit voice entry (a vtable method): counts the delay down, plays the pending cue, ages the entry and drops finished handles. |
| [UserSituation_IsMet](../functions/UserSituation_IsMet.md) | `0x1400FF8A4` | Answers whether a UserSituation condition (nxd table 90, keyed by situation and entry) holds; the UI asks it to show or lock features. |
| [UserSituation_SetValue](../functions/UserSituation_SetValue.md) | `0x1400FF660` | Sets one situation counter and tells the registered listeners. |
| [UserSituation_TestCheck](../functions/UserSituation_TestCheck.md) | `0x1400FFAF0` | One check of a UserSituation row against the situation store (qword_143CD9DE0): a flag byte, a counter compare or a scene variable. |
| [WorldEncounter_Roll](../functions/WorldEncounter_Roll.md) | `0x140248BE4` | Decides whether a random battle starts at a battleground and which formation it uses. |
| [WorldEvent_StartFromResult](../functions/WorldEvent_StartFromResult.md) | `0x1402481B4` | Starts the story event a location's settlement conditions answered: writes its number to event variable 39 and pushes the screen wipe that leads into its scene. |
| [WorldMap_ApplyProgressInfo](../functions/WorldMap_ApplyProgressInfo.md) | `0x140341094` | Applies the world-map progress rows that the story counters select to the world-map location values. |
| [WorldMap_BeginAction](../functions/WorldMap_BeginAction.md) | `0x1402D0538` | Readies the world map before an action starts (a message shown, a road growing): resets the map menu's step words. |
| [WorldMap_DrawPlaceLabel](../functions/WorldMap_DrawPlaceLabel.md) | `0x1403433FC` | Draws the label of the place under the cursor on the old world map, as one frame of a widget animation. |
| [WorldMap_GuideKeyForCursor](../functions/WorldMap_GuideKeyForCursor.md) | `0x14015B970` | Returns the UIButtonGuide key of the world map footer for the location under the cursor. |
| [WorldMap_InitLocations](../functions/WorldMap_InitLocations.md) | `0x14033EC0C` | Sets up the world-map screen: the sprite piece list, the location markers and the road markers. |
| [WorldMap_ListArrivalChoices](../functions/WorldMap_ListArrivalChoices.md) | `0x140344A64` | Lists what a place offers the party that has just arrived for the first time. |
| [WorldMap_MoveCursorToTown](../functions/WorldMap_MoveCursorToTown.md) | `0x1402D1778` | Moves the world-map cursor to a town from a settlement action. |
| [WorldMap_OnBecomeTop](../functions/WorldMap_OnBecomeTop.md) | `0x1402D04B8` | Runs when the world map is the top menu again, for example when the main menu closes over it: reads the gil anew and looks for an action to run. |
| [WorldMap_OpenBaseForTown](../functions/WorldMap_OpenBaseForTown.md) | `0x1402D1CD8` | Opens the base screen of a town from a settlement action. |
| [WorldMap_RefreshLocation](../functions/WorldMap_RefreshLocation.md) | `0x140340FD0` | Makes the world map show a place as it is now: on the map or not, its errand mark, its story mark. |
| [WorldMap_RunSettlementActions](../functions/WorldMap_RunSettlementActions.md) | `0x1402D05A0` | Evaluates the current town's settlement conditions with mask 0x1F80 and runs the first action found; when none, shows the automatic guides. |
| [WorldMap_StartAfterSetUp](../functions/WorldMap_StartAfterSetUp.md) | `0x14033F8C0` | The last step of setting up the world map: serves the requests that two flag words hold, or, with none, looks for a message or an action at the party's place. |
| [WorldMap_StartEventHere](../functions/WorldMap_StartEventHere.md) | `0x140247E10` | Starts the story event waiting at the location Ramza stands on (the Progress Story command). |
| [WorldMap_StartRoadAnimation](../functions/WorldMap_StartRoadAnimation.md) | `0x1402D19C8` | Starts the animation that opens or closes a world-map road. |
| [WorldMap_TravelOrStartEvent](../functions/WorldMap_TravelOrStartEvent.md) | `0x140247E8C` | The world map's travel command: starts the story event waiting where Ramza stands when the destination is that location, else plans and starts the walk to the destination. |
| [WorldMapScreen_GetLocationCentre](../functions/WorldMapScreen_GetLocationCentre.md) | `0x14015C9BC` | Gives the middle of a place's picture on the world map. |
| [WorldMapScreen_IsLocationChanging](../functions/WorldMapScreen_IsLocationChanging.md) | `0x14015BD84` | Tells whether a place without a picture of its own is still appearing or vanishing. |
| [WorldMenu_ShowPagedMessage](../functions/WorldMenu_ShowPagedMessage.md) | `0x1403460C8` | Opens a paged message window of the old world menu for an event text id and pushes it as screen kind 51. |
| [WorldRoad_FindByTowns](../functions/WorldRoad_FindByTowns.md) | `0x140341B64` | Finds the road between two towns and prepares its animation data. |
| [WorldRoads_BuildMarkers](../functions/WorldRoads_BuildMarkers.md) | `0x140341788` | Builds the drawable marker points of every open road on the world map. |
| [WorldRoute_Search](../functions/WorldRoute_Search.md) | `0x1402471FC` | Recursive shortest-route search over the open world-map roads; keeps the best road list. |
| [WorldWalk_IsHeldByEvent](../functions/WorldWalk_IsHeldByEvent.md) | `0x140247D70` | Whether the party may not leave its place by the next road of the walk because the event waiting there was put off. |
| [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md) | `0x1402482F8` | The per-frame task of a world-map walk along roads: advances the step counter, places the figure between the two end points of the stretch, loads the next stretch and ends the walk at the last one. |
| [WorldWalk_StartSegment](../functions/WorldWalk_StartSegment.md) | `0x140341A0C` | Loads one stretch of a world-map road (the way point at index segment to the next one) into the walker: its two end points, heading and length, in either direction. |
| [WorldWalk_UpdateFigure](../functions/WorldWalk_UpdateFigure.md) | `0x1403423B8` | Turns the walk figure's change flags into the figure's animation id and its drawn position. |
| [WorldWeather_Update](../functions/WorldWeather_Update.md) | `0x140304330` | Updates the world map weather level when the calendar advances. |

## Structures (41)

| Name | Size (bytes) | Summary |
|---|---|---|
| [BufferPointer](../structs/BufferPointer.md) | 8 | One row of the EventWorkBufferPointers table. |
| [CalendarDateRow](../structs/CalendarDateRow.md) | 2 | One row of CalendarTrackedDates. |
| [EventBalloonRecord](../structs/EventBalloonRecord.md) | 1592 | One event balloon as EventMessage_ShowBalloon types it: records from +16 of the block at qword_143CD9E20, one for each of the two sides and number 2 for the box with no portrait. |
| [EventControl](../structs/EventControl.md) | 64 | ffto::Game::Event::EventControl (vtable 0x140713658), the singleton at g_EventControl: the event-script pause overlay and its hold-to-skip. |
| [EventGenericLookSet](../structs/EventGenericLookSet.md) | 32 | One row of the EventGenericLookSets table. |
| [EventIdDatabase](../structs/EventIdDatabase.md) |  | The object in g_EventIdDatabase: a map from event number to the ScenarioId row that holds its dialogue file, with the group lists used to load the texts of related events together. |
| [EventOperandLengthRow](../structs/EventOperandLengthRow.md) | 1 | Operand length of one opcode. |
| [EventPanelRow](../structs/EventPanelRow.md) | 56 | One row of the EventPanelRows tables: a full screen picture. |
| [EventSideYaw](../structs/EventSideYaw.md) | 2 | One row of the EventSideYawTargets table. |
| [EventSoundGroup](../structs/EventSoundGroup.md) | 4 | One row of the EventSoundGroups table: four sound effect numbers played together. |
| [EventViewerEntry](../structs/EventViewerEntry.md) | 2 | One row of the EventViewerList table. |
| [EventWaitState](../structs/EventWaitState.md) |  | The record at qword_143CD9DF8 that event instruction 0x7E reads for variable 87; only these fields were read. |
| [EventWindowCommandRecord](../structs/EventWindowCommandRecord.md) | 12 | One recorded command tag of an event window text: where it sat in the text and its value. |
| [FaceShapeId](../structs/FaceShapeId.md) | 4 | One row of the FaceSlotShapeIds table. |
| [LocationMarker](../structs/LocationMarker.md) | 8 | One row of the LocationMarkerOffsets table. |
| [MovieSubtitlePlayer](../structs/MovieSubtitlePlayer.md) |  | The state of the movie subtitle player (the object at +72 of the movie screen object that MovieSubtitles_Step runs for): which UISubtitles set it plays, the next entry, the current line and the timeline steps it last... |
| [MusicSlotRecordsRow](../structs/MusicSlotRecordsRow.md) | 12 | One row of the MusicSlotRecords table. |
| [NxdDataEnhancedBattleEventRow](../structs/NxdDataEnhancedBattleEventRow.md) | 40 | One row of the nxd.enhanced_battle_event table (data table). |
| [NxdDataEnhancedWorldEventRow](../structs/NxdDataEnhancedWorldEventRow.md) | 32 | One row of the nxd.enhanced_world_event table (data table). |
| [NxdDataEventCharaDrawRow](../structs/NxdDataEventCharaDrawRow.md) | 20 | One row of the nxd.event_chara_draw table (data table). |
| [NxdDataEventFlagRow](../structs/NxdDataEventFlagRow.md) | 8 | One row of the nxd.event_flag table (data table). |
| [NxdDataEventIdRow](../structs/NxdDataEventIdRow.md) | 44 | One row of the nxd.event_id table (data table). |
| [NxdDataGameFlagRow](../structs/NxdDataGameFlagRow.md) | 8 | One row of the nxd.game_flag table (data table). |
| [NxdDataScenarioIdRow](../structs/NxdDataScenarioIdRow.md) | 16 | One row of the nxd.scenario_id table (data table). |
| [PoseCodeFlag](../structs/PoseCodeFlag.md) | 1 | One row of the EventPoseCodeFlags table. |
| [RandomEncounterRow](../structs/RandomEncounterRow.md) | 24 | One row of the RandomEncounters table. |
| [RoadPointList](../structs/RoadPointList.md) |  | The drawn way points of one world-map road (exe.worldmap.road_point_lists, 48 pointers, roads 0..47). |
| [RoadPointListPointer](../structs/RoadPointListPointer.md) | 8 | One row of the RoadPointLists table. |
| [RoadRecord](../structs/RoadRecord.md) |  | One road of the world map as the executable stores it: a four-byte header followed by its way points. |
| [RoadWayPoint](../structs/RoadWayPoint.md) | 12 | One way point of a world-map road: its position, the heading of the stretch that starts there and that stretch's walk length. |
| [ScenarioSetupRow](../structs/ScenarioSetupRow.md) | 24 | One row of the ScenarioSetup table: the scene setup of one story event, keyed by the event number; read field by field by ScenarioSetup_ApplyRecord (scene variables) and turned into the per-event word. |
| [SettlementEventPick](../structs/SettlementEventPick.md) | 10 | One row of the SettlementEventPicks table. |
| [SituationCaptionObject](../structs/SituationCaptionObject.md) |  | The caption object a situation caption event (opcode 0xC4) fills and steps: the showing time and its counter. |
| [SoundManagerMusicInsert](../structs/SoundManagerMusicInsert.md) |  | The sound manager fields that hold the music transition list and the single 'temporary music insert' countdown (offsets relative to g_SoundManager). |
| [SoundTransitionNode](../structs/SoundTransitionNode.md) | 48 | One node of the sound manager's music transition list (the manager object plus 0x530): a queued background-music transition with its two countdowns' first half and the music state to restore. |
| [SpritePieceTemplate](../structs/SpritePieceTemplate.md) | 24 | One row of the WorldMapSpritePieceTemplates table. |
| [TownMenuKind](../structs/TownMenuKind.md) | 4 | One row of the TownMenuKindBySettlement table. |
| [TriggerConditionArgCount](../structs/TriggerConditionArgCount.md) | 1 | One row of the TriggerConditionArgCounts table. |
| [UnitVoiceEntry](../structs/UnitVoiceEntry.md) | 48 | The object (at +16 of a 72-byte list node) that plays the menu and deployment voice lines of one voice pattern. |
| [WorldMapMarkerRecord](../structs/WorldMapMarkerRecord.md) | 52 | One of the 48 marker records (base unk_140D4AFD0) that WorldMap_InitLocations builds from the rows of LocationMarkerOffsets. |
| [WorldMapRoad](../structs/WorldMapRoad.md) | 8 | One row of the WorldMapRoads table. |

## Globals (15)

| Name | Address | Type | Summary |
|---|---|---|---|
| [g_BattleCheckUnit](../globals/g_BattleCheckUnit.md) | `0x1407DC494` | `u32` | The unit (battle record 0..20, 255 = none) the battle's trigger conditions refer to: kind 8 stores its unit here once its first guards pass, and BattleEventCond_Eval reads it for the conditions that name the checked... |
| [g_BattleParkedEvent](../globals/g_BattleParkedEvent.md) | `0x142FF8274` | `u32` | The event number a probe of the battle's end check (BattleMsg_Dispatch kind 8, mode 2) parked: the event a trigger row fired (scene variable 39 is put back), or 400 / 402 / 401 for the defeat, the victory and the start. |
| [g_BattleTriggerChainCount](../globals/g_BattleTriggerChainCount.md) | `0x140D407CC` | `u16` | Set while the battle's trigger rows are to be checked: the battle's end check runs SceneTransition_CheckTables only while it is non-zero, and otherwise runs the stock start / outcome tests instead. |
| [g_EventBalloonBlock](../globals/g_EventBalloonBlock.md) | `0x143CD9E20` | `void *` | The block that holds the event balloon records (EventBalloonRecord), 1592 bytes each from +16. |
| [g_EventKeepAutoLatch](../globals/g_EventKeepAutoLatch.md) | `0x140C6AD73` | `uint8` | 1 after auto-advance was switched on with action 91 while the setting enableEventKeepAuto is on; EventControl_RunningTick then switches auto on again in the next event; 0 after auto is switched off. |
| [g_EventPreviewFace](../globals/g_EventPreviewFace.md) | `0x142FCF86C` | `int` | The face an event's unit preview shows when the unit's own record gives none; sub_140214404 reads it. |
| [g_EventScriptBuffer](../globals/g_EventScriptBuffer.md) | `0x140D3CD50` | `uint8[10240]` | The 0x2800-byte event-script file image the script loader fills and the event interpreter runs. |
| [g_EventScriptPtr](../globals/g_EventScriptPtr.md) | `0x140D40A90` | `uint8 *` | The event buffer (size word, then the script) as the interpreter and its searches read it. |
| [g_EventScriptRestoreOffset](../globals/g_EventScriptRestoreOffset.md) | `0x142FF827C` | `int` | The position EventScript_Run starts at while a battle save is being restored. |
| [g_EventWaitState](../globals/g_EventWaitState.md) | `0x143CD9DF8` | `EventWaitState *` | The record with the frame counter and the balloon flag that event instruction 0x7E waits on for variable 87. |
| [g_EventWorkPtr](../globals/g_EventWorkPtr.md) | `0x14078DCE8` | `ptr` | Pointer to the event work block at 0x140D40060; the event tasks reach their work area through it. |
| [g_ScreenFade](../globals/g_ScreenFade.md) | `0x142FF9E08` | `uint64` | The fade and skip state: the low dword is the fade alpha, the high dword the skip state (0 none, 1 requested, 2 skipping). |
| [g_SkipRequestSource](../globals/g_SkipRequestSource.md) | `0x142FF9EF4` | `uint64` | The skip-request source: its high dword is copied into the fade/skip state by the event runner. |
| [g_WorldWalkFigure](../globals/g_WorldWalkFigure.md) | `0x140D493E0` | `event system` | qword: flags of the walking figure (bit 0 position changed, bit 1 heading changed, bit 2 selects the animation set), the high dword is the heading; the figure position is the qword at +0x10 (0x140D493F0) |
| [g_WorldWalkState](../globals/g_WorldWalkState.md) | `0x140D8DBB0` | `event system` | block: the state of the world-map walk along roads (flag dword: bit 0 active, bit 1 reversed; road index +4, segment index +8, segment count +12, step counter +16, stretch length +20, locations +104 / +108, heading... |

## Registries (6)

| Name | Summary |
|---|---|
| [BattleTriggerConditionOpcodes](../registries/BattleTriggerConditionOpcodes.md) | The opcodes of the battle trigger-condition words (the EnhancedBattleEvent condition column), with the result of BattleEventCond_Eval and the number of argument words the builder writes after each. |
| [EventVariableRanges](../registries/EventVariableRanges.md) | The runs of event variable ids that mirror a game table: the id is a base plus the row key of that table, and the value is a flag or a small state. |
| [EventVariables](../registries/EventVariables.md) | The event variable space: 1024 ids that the event scripts, the world map, the menus and the battle loader read and write through one accessor. |
| [EventWindowCommandWords](../registries/EventWindowCommandWords.md) | The eight command words of the event window text (exe.ui.event_command_names): the index of a word is its meaning. |
| [SeDefineLinkTypes](../registries/SeDefineLinkTypes.md) | The link type words of a SeDefine row (the user-interface sound table) and what the play and stop routines do with the linked id. |
| [SettlementConditionOpcodes](../registries/SettlementConditionOpcodes.md) | The 44 opcodes of the settlement condition words (the EnhancedWorldEvent condition column): each is a test (it can fail the entry), an action (it sets result bits that the caller asking for them acts on), or a skip... |

## File formats (5)

| Name | Extension | Summary |
|---|---|---|
| [BookScript](../formats/BookScript.md) |  | How a book of the Reading Materials is played: a list of steps, each a run of 4-byte commands. |
| [EvtchrBlock](../formats/EvtchrBlock.md) |  | One event character sprite: a pose library of one character (or a prop set) for story scenes, with its own sequences, frame records, 16 palettes and a 4-bit picture. |
| [SeadConfigFile](../formats/SeadConfigFile.md) | `.config` | Driver configuration for the SEAD sound engine (sound/driverconfig/sead.config, 8,912 bytes): a 'scnf' container with 13 chunks for the category tree, mixer buses, category layers, events, effect presets, curves and... |
| [SoundBankSab](../formats/SoundBankSab.md) | `.sab` | SEAD sound bank (tag sabf, version 2): every sound effect, music track, voice line and movie soundtrack of the game. |
| [SoundCommandStreams](../formats/SoundCommandStreams.md) | `.sab` | The two small command lists inside a sound bank. |

## Flows (8)

| Name | Summary |
|---|---|
| [BattleEventStartFlow](../flows/BattleEventStartFlow.md) | How the battle runs an event script in the middle of a fight. |
| [BattleTriggerConditionsFromRowsToScan](../flows/BattleTriggerConditionsFromRowsToScan.md) | How the EnhancedBattleEvent rows of a scenario become the battle trigger-condition words and when they are scanned. |
| [MessageBalloonShowHide](../flows/MessageBalloonShowHide.md) | How a message balloon is shown and hidden by its MessageWindowAnimationType row: the hide state runs out, then the show state starts, and the text loop can force a render flush. |
| [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md) | How the subtitles of a movie are started from the UISubtitles rows while the movie plays. |
| [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md) | How the dialogue file of an event is found and loaded before the event's script runs. |
| [WorldMapRoadOpenOrClose](../flows/WorldMapRoadOpenOrClose.md) | How a settlement condition entry opens or closes a world-map road: from the condition words to the road flag in the event variables. |
| [WorldMapStoryEventFlow](../flows/WorldMapStoryEventFlow.md) | How the world map starts a story event and what its scene plays. |
| [WorldMapWalkAlongARoad](../flows/WorldMapWalkAlongARoad.md) | How the figure walks a road: a stretch is loaded, the step counter runs to its length, the next stretch is loaded, the last one ends the walk. |

## Observed behaviours (53)

| Name | Scope | Summary |
|---|---|---|
| [AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags](../behaviors/AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags.md) | engine (end of a battle) | At the end of a battle AfterBattle_StoreUnits decides which battle units go into the save's unit records. |
| [BattleEventChecksPerTurn](../behaviors/BattleEventChecksPerTurn.md) | engine (battle turns) | When the battle checks for events (the end check, BattleMsg_Dispatch kind 8, which runs the trigger rows): twice at each unit's turn start and once after each move or action in mode 0 (BattleTurn_EventCheck), and... |
| [CaptionLinkKinds](../behaviors/CaptionLinkKinds.md) | engine (event captions) | A Caption row's link word decides what kind of caption an event shows. |
| [ChapterPictureFromChapterFile](../behaviors/ChapterPictureFromChapterFile.md) | engine (chapter titles, Game Over, the ending) | The event instruction 0x7D shows one of 13 full screen pictures; the ChapterFile row of the same number says whether Enhanced draws a picture of its own with it: for the first four pictures of the ending. |
| [EntryRowMarksEventSkipOnce](../behaviors/EntryRowMarksEventSkipOnce.md) | engine (event skip) | An entry override row can mark its battle's events as skippable only once: the interpreter checks bytes +0x93, +0x94 and +0x95 of the battle's first row along with the EventId skip-once byte. |
| [ErrandTownIsAByte](../behaviors/ErrandTownIsAByte.md) | engine (errands) | An errand under way remembers the town it was sent from in one byte. |
| [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md) | engine (EnhancedBattleEvent, EnhancedWorldEvent) | Both condition tables are byte-code built from rows: a row is one word (the opcode) plus the argument columns that opcode uses; an entry is an AND chain that ends at the first false test or at an action. |
| [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md) | engine (EventId table) | The read EventId columns and what the code does with them: message_group (message loading), skip_fixup (a fix-up of a skipped event), no_weather_sound, no_story_prompt, no_turn_voice, sead_state_parameter. |
| [EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping](../behaviors/EventIdRowOfTheCurrentEventIsReadWithoutANullTestWhenSkipping.md) | engine (event script load, EventId table) | When the current event changes and skipping is enabled, EventScript_LoadCurrent looks up the EventId row (data table 156) of the event number and reads its byte +32 without testing the lookup result: an event number... |
| [EventScriptPositions](../behaviors/EventScriptPositions.md) |  | How the running event's script is addressed: by a signed 32-bit offset from the head of the event buffer (its 4-byte size word included) or by a full address. |
| [EventScriptsNameUnitsByARecordByte](../behaviors/EventScriptsNameUnitsByARecordByte.md) | engine (event scripts, unit references) | An event script names a battle unit by the event unit number in record byte +0x191, not by its slot; the resolver turns it into the unit's drawing slot. |
| [EventScriptWordUse](../behaviors/EventScriptWordUse.md) | event variables 0..127 in the Enhanced event scripts | Which whole-number variables (0..127) the 560 Enhanced event scripts touch through the variable arithmetic. |
| [EventSoundGroupAndMusicSlotOperandWidths](../behaviors/EventSoundGroupAndMusicSlotOperandWidths.md) | engine (event sound commands) | The event sound group number reaches the player as a byte of a command record (class 44), as the replay of that byte from a word of the command state, or as the value of event variable 93 (a 32-bit cell); the music... |
| [EventSpritesInStockScripts](../behaviors/EventSpritesInStockScripts.md) | engine (event scripts) | How the stock enhanced event scripts use event character sprites: always opcode 0x58 (load) followed by 0x59 (show), often 0x7F (palette); 33 of the events are story battle scenes. |
| [EventVariableWriteLock](../behaviors/EventVariableWriteLock.md) | event variables | The rule that decides whether a store into the event variable space is kept. |
| [EventViewerReplayBattle](../behaviors/EventViewerReplayBattle.md) | event viewer replays of story events set on a battle map | A replay from the event viewer of a story event that plays on a battle map builds the battle scene: the battle controller exists and the battle unit table holds the scene's units, so code that reads battle units... |
| [GameSoundChannels](../behaviors/GameSoundChannels.md) | ffto::Game::Sound::GameSoundManager (global g_SoundManager) | The game sound manager owns a 5-layer by 23-channel table of sound resources. |
| [MovieSoundBanks](../behaviors/MovieSoundBanks.md) | sound/movie/*.sab and nxd.MovieData | The 86 movie sound files are 14 real folders (movie0000..movie0130) of six single-stream banks (bgm/voice/se x en/ja) plus two stray type-4005 test banks in movie0140; each real bank is one stereo 48 kHz HCA stream... |
| [MusicCommandWordHasEighteenOperandsAndSixOfThemOnlyWriteZeroOrTestNonzero](../behaviors/MusicCommandWordHasEighteenOperandsAndSixOfThemOnlyWriteZeroOrTestNonzero.md) | engine (event command state) | The 16-bit word at 0x14186246A (the music id and slot of the command state) is addressed by eighteen instructions in seven functions; six of them only clear it or test it for nonzero, twelve read the id or the slot... |
| [MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath](../behaviors/MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath.md) | engine (music requests) | The music sound id (1-based; the file is `sound/music/music_%05u.sab` of id minus one) reaches the music player by four routes with different widths: a command byte, a 16-bit state word shared with the slot number, a... |
| [MusicParameterOfTheAudioQueueIsASmallConstantOrTheCommandWord](../behaviors/MusicParameterOfTheAudioQueueIsASmallConstantOrTheCommandWord.md) | engine (audio command queue, kind 1) | Every stock producer of a kind 1 (play music) entry of the audio command queue passes either a small constant or the 16-bit command word of the command state; no stock parameter has a bit above 0x2FF set, so bits 12... |
| [MusicTrackFilesAreOpenedByNameThroughTheFileManager](../behaviors/MusicTrackFilesAreOpenedByNameThroughTheFileManager.md) | engine (music) | A music change queued on the audio command queue ends in EventMusic_LoadTrack, which builds the file name sound/music/music_NNNNN.sab from the track number (the music id minus 1) and opens it through the game's file... |
| [MusicTrackIndex](../behaviors/MusicTrackIndex.md) | sound/music/*.sab and the music tables | Every one of the 100 music banks maps a file index 0..99 to music id 1..100 (SoundEnhanced rows 150..249, resource 10..109), BGM mode rows/titles, BGMTransition and Jingle rows, and ScenarioSetup scene usage; 64... |
| [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md) | engine (background music transitions) | A BGMTransition row gives two durations in seconds: how long the queued transition holds before music slot 1 is replaced by sound id 127, and how long a temporary music insert plays before the earlier music is restored. |
| [PendingMovieHandoff](../behaviors/PendingMovieHandoff.md) | engine (movie playback) | A movie chosen from the PSPMovieFile table waits in a one-byte slot until the movie-start state takes it. |
| [RumourNewFlagsAreIndexedByTheLowByteOfTheId](../behaviors/RumourNewFlagsAreIndexedByTheLowByteOfTheId.md) | engine (tavern rumours) | Every reader and the writer of the rumour new flags guards the index with a test of the LOW BYTE of the id (taken as a signed byte, it must be 0..63, and that byte is the index), so an id whose low byte is 0..63... |
| [RumourReadWritesEventVariables](../behaviors/RumourReadWritesEventVariables.md) | engine (tavern) | Reading a rumour that has a counter raises the counter once and then writes the event variables listed in its row; the variable number 102 is a prefix, not a variable. |
| [ScenarioSetupRowReaders](../behaviors/ScenarioSetupRowReaders.md) | engine (scenario setup rows, 24 bytes each) | Which bytes of a scenario setup row are read and where. |
| [ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture](../behaviors/ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture.md) | engine (scenario setup, battle capture) | The scenario setup records are turned into one 16-bit word per EVENT NUMBER (an 887-word array indexed by scene variable 39); a word holds a 10-bit link to another record by event number plus flag bits, and the... |
| [SceneScriptsNameStoryCharactersByCharacterByte](../behaviors/SceneScriptsNameStoryCharactersByCharacterByte.md) | engine (event unit references) | An event instruction's unit reference is first looked up as an event unit number; when none matches and the reference is 1 to 73, 162 or 163, EventRef_ResolveSlot takes the unit whose character byte it is... |
| [SceneSkipState](../behaviors/SceneSkipState.md) | every skippable story scene: event scripts (world map, town, battle) and movies | Whether the scene on screen can be skipped with the pause overlay + hold, and which kind of scene it is, read from memory without any input. |
| [ScreenMusicComesFromBGMTransitionRows](../behaviors/ScreenMusicComesFromBGMTransitionRows.md) | engine (music) | Screens such as the title's play-mode page, the save and load list and the tavern start their music through sub_1401D9174 with a BGMTransition row number: the row names a SoundEnhanced row, whose Unknown10 is the... |
| [SeadConfigMixer](../behaviors/SeadConfigMixer.md) | SEAD driver configuration (sead.config) | The SEAD mixer organises voices into seven hierarchical categories with voice limits, five named category layers plus two built-in layers, and ten routed buses with analysis sends. |
| [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md) | every SEAD sound bank (.sab) the game plays | Playing a bank's sound walks a chain: Sound, Sequence, Track, Material. |
| [SoundCuesAreRemappedBeforeTheyPlay](../behaviors/SoundCuesAreRemappedBeforeTheyPlay.md) | engine | Every sound cue goes through SoundCue_Play, which first remaps it with IdRemap_Lookup (table g_IdRemapPairs, 406 rows of 7 from/to pairs) and drops any result above 0x2B1. |
| [SoundTakeSelection](../behaviors/SoundTakeSelection.md) | the six Sound classes of the SEAD driver and the takes of one Sound | A Sound can hold several takes. |
| [StockTown22Entry11WritesVariable0](../behaviors/StockTown22Entry11WritesVariable0.md) | engine (EnhancedWorldEvent, stock data) | The stock entry 11 of town 22 (opcode 31 with values [0]) makes the callers that act on mask 64 write event variable 0 = 0 whenever it is reached. |
| [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md) | story scenes: a dialogue balloon with several selectable lines | A choice balloon is an ordinary dialogue line whose text holds the tags <cursor> and <cursorend>: the lines from the one of <cursor> to the one of <cursorend> are the options (EventText_ParseChoice). |
| [StoryDismissesPartyUnitsByCharacterByte](../behaviors/StoryDismissesPartyUnitsByCharacterByte.md) | engine (story event scripts) | A story scene takes a unit out of the party with event opcode 0x7A, which finds the first live unit-save entry whose first byte (the character byte) equals its operand and marks it empty; the job is not compared. |
| [StoryEventListBuildsASharedBoardArrayFromBitVariablesAndHoldsTextReferences](../behaviors/StoryEventListBuildsASharedBoardArrayFromBitVariablesAndHoldsTextReferences.md) | engine (tavern list pages, story event list) | A list of replayable story events has 78 entries: 64 plain ones that read event variables 444 to 507 and 14 special ones that read 427 to 440 (only 430, 433 and 440 can be listed); a listed entry is a 16-bit text... |
| [StoryProgressEventVariable110DecidesWhichStoryBattleAWorldMapSiteLoads](../behaviors/StoryProgressEventVariable110DecidesWhichStoryBattleAWorldMapSiteLoads.md) | engine (story progress) | Event variable 110 holds the story's progress step. |
| [StoryStepCountsTheStoryScenes](../behaviors/StoryStepCountsTheStoryScenes.md) | engine (story event scripts) | Event variable 110, the story step, is set by the stock Enhanced story scripts one value per story scene: each such script clears it (opcode 0xBE) and adds a fixed number (opcode 0xB0), from 1 in event 12 up to 53 in... |
| [TavernRumoursListGossipRowsByIdTownMaskAndUnlockVariable](../behaviors/TavernRumoursListGossipRowsByIdTownMaskAndUnlockVariable.md) | engine (tavern rumours) | The tavern's Rumors list holds the nxd Gossip rows whose ids pass an availability test: ids 0..63 are walked; an id is listed when its Gossip row exists, its condition is met, and either its Gossip flag is set or the... |
| [TestBattleModeVariable510](../behaviors/TestBattleModeVariable510.md) | engine (battle set-up) | Variable 510 marks a test battle started from the old world menu's map number entry; several battle set-up steps read it and take a shortened path. |
| [TodaysCalendarDateIsHeldInEventVariables46And47](../behaviors/TodaysCalendarDateIsHeldInEventVariables46And47.md) | engine (calendar) | The calendar's current month and day are event variables 46 (month 1..12) and 47 (day). |
| [TownNewsMessages](../behaviors/TownNewsMessages.md) | engine (world map) | The messages that tell of new stock, rumours and errands when the world map comes up: each is counted over the game's own towns only. |
| [TrackedDateCountersAreCopiedBySixteenByteMovesInFiveSequences](../behaviors/TrackedDateCountersAreCopiedBySixteenByteMovesInFiveSequences.md) | engine (calendar counters) | Outside the two counting loops, the 64 counter bytes are moved only by sequences of four 16-byte moves: the save pack and unpack, the checkpoint writer and reader, the battle capture's errand-state copy in both... |
| [TrackedDateCountersAreCountedByTwoFunctionsAndShownByTheLevelListPage](../behaviors/TrackedDateCountersAreCountedByTwoFunctionsAndShownByTheLevelListPage.md) | engine (calendar counters, second tavern list) | Each of 64 tracked date slots owns one counter byte (cap 99) in a 64-byte block; the daily calendar tick and the jump by N days count a slot when its date is reached; the page of the second tavern list prints the... |
| [TrackedDateLoopsVisitEverySlotBelowTheirBoundAndTheJumpAddsTheYearsToEachOne](../behaviors/TrackedDateLoopsVisitEverySlotBelowTheirBoundAndTheJumpAddsTheYearsToEachOne.md) | engine (calendar counters) | The daily tick and the jump by N days walk the slots from 1 (the tick) or 0 (the jump) up to a bound of 64 and treat every slot they visit alike: the tick counts a slot whose pair equals today, the jump adds the... |
| [UserSituationRowHasThreeCheckSlots](../behaviors/UserSituationRowHasThreeCheckSlots.md) | engine (conditions) | A UserSituation entry holds exactly three check slots; each slot has a check type, a subject, a second subject, two values and a blocking result. |
| [VoiceBankIndex](../behaviors/VoiceBankIndex.md) | sound/voice/*.sab, nxd.VoicePattern, nxd.UnitVoice, nxd.BattleVoice, nxd.FacilityVoicePattern, nxd.BattleVoiceGroupRate and the text tables | The 14,355 voice banks are 171 multi-cue unlines banks (sparse cue slots with 1..10 takes) and 14,051 per-line banks (one sound each); 14,208 PZD voiced lines map to them, including 6,783... |
| [WeatherBySeasonIndexing](../behaviors/WeatherBySeasonIndexing.md) | engine (weather table, 56 bytes) | How WorldWeather_Update indexes its table: boundaries at +48, season picks, adjustments in a 4 x 10 block. |
| [WorldMapEventPutOff](../behaviors/WorldMapEventPutOff.md) | engine (world map) | What the world map remembers of a story event the player has put off (Cancel in the window before a battle): where it waits and by which road the party came, so that only the way back is open. |

## Tables (29)

| Name | Storage | NXD table id | Rows | Summary |
|---|---|---|---|---|
| [CalendarTrackedDates](../tables/CalendarTrackedDates.md) | Executable |  | 64 rows of 2 bytes | Month and day of 63 tracked dates; slot 0 is the player's date from event variables 95 and 96. |
| [EventCommandHandlers](../tables/EventCommandHandlers.md) | Executable |  | 54 rows of 8 bytes | Handler registry read by EventCmd_Run: one function pointer per event command. |
| [EventGenericLookSets](../tables/EventGenericLookSets.md) | Executable |  | 8 rows of 32 bytes | Eight sets of eight portraits a speech balloon can show in place of its speaker's own. |
| [EventOperandLengths](../tables/EventOperandLengths.md) | Executable |  | 256 rows of 1 byte | Operand byte count of every event script opcode; the instruction length reader and three other event functions use it. |
| [EventPanelRowsDefault](../tables/EventPanelRowsDefault.md) | Executable (initialised data) |  | 13 rows of 56 bytes | The full screen pictures of the event instruction 0x7D: the chapter titles (rows 0 to 6), Game Over (7) and the five pictures of the ending (8 to 12); for every language except language 0. |
| [EventPanelRowsLanguage0](../tables/EventPanelRowsLanguage0.md) | Executable (initialised data) |  | 13 rows of 56 bytes | The full screen pictures of the event instruction 0x7D (chapter titles, Game Over, the ending) for language 0. |
| [EventPoseCodeFlags](../tables/EventPoseCodeFlags.md) | Executable |  | 83 rows of 1 bytes | Face code to portrait cell remap read by the unit status portrait page builder (index = face code, value = cell index). |
| [EventSideYawTargets](../tables/EventSideYawTargets.md) | Executable |  | 4 rows of 2 bytes | The four facing yaw angles an event turn command may snap to. |
| [EventSoundGroups](../tables/EventSoundGroups.md) | Executable |  | 56 rows of 4 bytes | Four sound effect numbers per group, played together by one event command. |
| [EventViewerList](../tables/EventViewerList.md) | Executable (initialised data) |  | 88 rows of 2 bytes | Story event numbers of the scenes in the replay list. |
| [EventWorkBufferPointers](../tables/EventWorkBufferPointers.md) | Executable (initialised data) |  | 8 rows of 8 bytes | Descriptor {flags, count, 8 buffer pointers} of event work buffers. |
| [FaceSlotShapeIds](../tables/FaceSlotShapeIds.md) | Executable |  | 82 rows of 4 bytes | Sprite shape number for each dialogue face slot below 0x52. |
| [LocationMarkerOffsets](../tables/LocationMarkerOffsets.md) | Executable |  | 48 rows of 8 bytes | Per world-map location slot, a small position and kind record used to build its marker. |
| [MusicSlotRecords](../tables/MusicSlotRecords.md) | Executable |  | 101 rows of 12 bytes (extent of the object) | Per event sound id: an enable flag and two numbers loaded into the music state when the slot is activated. |
| [NxdDataEnhancedBattleEvent](../tables/NxdDataEnhancedBattleEvent.md) | NXD file | 163 | 2274 rows of 40 bytes | Battle event scripting rows keyed by battle, step and sub-step: event type and character control id with other parameters. |
| [NxdDataEnhancedWorldEvent](../tables/NxdDataEnhancedWorldEvent.md) | NXD file | 199 | 540 rows of 32 bytes | World-map event rows keyed by event, step and sub-step: event type and parameters. |
| [NxdDataEventCharaDraw](../tables/NxdDataEventCharaDraw.md) | NXD file | 234 | 24 rows of 20 bytes | Event character draw settings keyed by event and slot; a character control id and parameters. |
| [NxdDataEventFlag](../tables/NxdDataEventFlag.md) | NXD file | 219 | 1024 rows of 8 bytes | Index of 1024 event flag slots; rows carry only a designer comment slot. |
| [NxdDataEventId](../tables/NxdDataEventId.md) | NXD file | 156 | 887 rows of 44 bytes | Per story event (887): sortie confirm link, sound state parameter and parameters. |
| [NxdDataGameFlag](../tables/NxdDataGameFlag.md) | NXD file | 91 | 32 rows of 8 bytes | Index of 32 game flags. |
| [NxdDataScenarioId](../tables/NxdDataScenarioId.md) | NXD file | 59 | 350 rows of 16 bytes | Scenario ids (350) with arrays of the event ids that belong to each. |
| [RandomEncounters](../tables/RandomEncounters.md) | Executable (initialised data) |  | 57 rows of 24 bytes | Random encounters: per battleground and arrival road, the chance and formations by story progress. |
| [RoadPointLists](../tables/RoadPointLists.md) | Executable |  | 48 rows of 8 bytes | Per road, the list of way points that gets drawn once the road is open. |
| [ScenarioSetup](../tables/ScenarioSetup.md) | Executable (initialised data) |  | 887 rows of 24 bytes | Per story event / scenario: its scene setup record (map and battle settings). |
| [SettlementEventPicks](../tables/SettlementEventPicks.md) | Executable (initialised data) |  | 11 rows of 10 bytes | Per settlement, which scene numbers a settlement event may pick (each of four values listed twice, so each has weight 2 of 8). |
| [SpritePieceTemplates](../tables/SpritePieceTemplates.md) | Executable (initialised data) |  | 221 rows of 24 bytes | Sprite piece templates of the world-map objects: thirteen sets of 17 pieces. |
| [TownMenuKindBySettlement](../tables/TownMenuKindBySettlement.md) | Executable |  | 44 rows of 4 bytes | Per settlement, whether it offers the three-row town menu (Outfitter, Tavern, Warriors' Guild). |
| [TriggerConditionArgCounts](../tables/TriggerConditionArgCounts.md) | Executable |  | 40 rows of 1 bytes | Argument count per trigger-condition opcode of the battle event condition lists. |
| [WorldMapRoads](../tables/WorldMapRoads.md) | Executable |  | 51 rows of 8 bytes | The 51 world-map roads: their two end locations, travel cost and drawn way points; event variable 556 + n opens road n. |
