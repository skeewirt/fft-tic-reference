# EventMessage_ShowBalloon

- **Address:** `0x14022284C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventMessage_ShowBalloon(void *state, void *setup, uint32_t *slot, void **out)`
- **Callers:** sub_14022347C (called from EventMessage_Task)
- **Callees:** EventText_ParseChoice, EventWindow_ChoiceInput, SceneTask_WaitFrame, GlobalWork_GetSpeedMultiplier, GlobalWork_GetFastForwardMode, EventControl_IsAutoAdvancing

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one dialogue balloon of the event window in the Enhanced build, from its opening to the press that closes it; for a choice line it runs the choice and writes the picked option to event variable 24.

## Behavior

- V: its one caller is sub_14022347C, which EventMessage_Task calls; sub_14022347C passes the message slot of the running task (off_140783088 + 8 * (dword_140D40948 << 8)) and the event window agent `*(*(qword_143CD9DA8 + 16) + 104)` is the window it drives.
- V: the line is parsed by EventText_ParseChoice into a 1592-byte text record (records from qword_143CD9E20 + 16); the record's byte +1584 says the line is a choice, its dwords +1576 / +1580 are the first and last option lines.
- V: for a choice line it sets the window's choice fields: cursor (+132) and first option (+144) to the first option line, last option (+148) to the last, the two override indexes (+136 hover, +140 press) to -1, and +152 / +156 / +160 from the setup (side and window size).
- V: each frame while the choice waits it calls EventWindow_ChoiceInput(window, the event button mask, ...); when that reports an answer it writes window +132 minus window +144 to dword 24 of the event variable store (off_1407830D8, so event variable 24 at 0x140D400C0) and returns.
- V (seen live 2026-12-09, a world scene's choice balloon): a hardware watch on 0x140D400C0 caught the write at 0x14022344F, inside this function, on each confirm; the classic choice loop in EventMessage_Task (the 0xFC case at 0x140224A2B) had no hit while the choice was up.
- V: the balloon's show / hide animation uses the MessageWindowAnimationType row of its key: duration = MessageWindowAnimation_DurationFrames (0x140223059); the hide state is played with MessageWindow_SwitchAnimationState(-1) and waited on while the duration is above 0 or the hide state is playing (near 0x140223535); then the show state (0); during the text loop MessageWindowAnimation_ForceDrawFlag (0x140222DAA) can force the render flush (0x140222E5C). Stock +4 names are 'ShowSpeedNormal' / 'ShowSpeedFast' / 'ShowSpeedSlow' / 'ShowNormalfont' and so on, +8 the matching 'Hide...' names.
- V: it types its line: the bytes typed are the dword +1560 of the balloon record (struct EventBalloonRecord); the line copy is capped at 519 bytes. EventBalloon_StartTyping starts it and EventBalloon_TypeStep advances it, at most one step per pass of the loop.
- V: a step is due when the accumulated frame time passes the next multiple of a fixed time set by the language and the window kind: 0.025 s (ja, cs, ct, ko), 0.015 s (en, fr, de); a choice balloon 0.01 / 0.005 s; the box with no portrait 0.06 / 0.02 s.
- V: the whole line appears at once on fast-forward, on a forced-draw animation flag, or on a confirm press unless the window's flags forbid it.
- V: whether the finished balloon waits for a press is the dword at g_CharaRenderMgr + 12064 + 664 x window: 1 = it closes by itself once the line is typed and its voice has ended. The spell chant's task (sub_140233588) writes 1 there after it has set the window up. The confirm test is sub_14022169C (sub_1402D9394 for the world map's balloons): the dword at +12080 + 664 x window holds the buttons that are not to count, the byte at +12084 says the balloon counts as pressed.

## State touched

- Calls: [EventText_ParseChoice](EventText_ParseChoice.md), [EventWindow_ChoiceInput](EventWindow_ChoiceInput.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [GlobalWork_GetSpeedMultiplier](GlobalWork_GetSpeedMultiplier.md), [GlobalWork_GetFastForwardMode](GlobalWork_GetFastForwardMode.md), [EventControl_IsAutoAdvancing](EventControl_IsAutoAdvancing.md)

## Referenced by

- Observed behaviours: [ShopVoiceLineHasVoiceFlag](../behaviors/ShopVoiceLineHasVoiceFlag.md), [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_14022284C. Read for the choice path (2026-12-09) and the typing (2026-12-24).

## Open questions

? the rest of the balloon (the page wait, the other branches of the setup).
