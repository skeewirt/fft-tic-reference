# BookScript

- **Kind:** file format
- **Area:** [Event system](../areas/event-system.md)
- **Read by:** [EventCmd_Run](../functions/EventCmd_Run.md), [ClassicMenu_LoadPageArtPack](../functions/ClassicMenu_LoadPageArtPack.md), [EventCmd_StartBookScript](../functions/EventCmd_StartBookScript.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a book of the Reading Materials is played: a list of steps, each a run of 4-byte commands. fftpack file 768 holds six of 12,288 bytes; the five books use the first five. ClassicMenu_LoadPageArtPack reads one into 0x140D4CC70 and EventCmd_Run runs it.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="count"></a>+0 | count | `u32` | V | 255 in the game's books; no code reads it. |
| <a id="step_offsets"></a>+4 | step_offsets | `u32[255]` | V | Where step 1, 2, ... begins, in bytes from the start of the script. A book begins with step 1. |
| <a id="commands"></a>+1024 | commands | `u8[][4]` | V | Commands: the class (0 to 53, the table g_EventCmdHandlers), then three operand bytes. |

## Behavior

- V (data): a page is EventCmd_StartMessage(page) and EventCmd_WaitIfBusy (until it is read); a step ends with EventCmd_JumpWait, which goes on to the next one, or EventCmd_SetJumpTarget(step) before it for another.
- V (data): a new picture is EventCmd_FadeOut(frames), EventCmd_WaitForFade, EventCmd_SnapFade, then EventCmd_SetBackdrop(row of nxd.NovelIcon), EventCmd_FadeIn(frames), EventCmd_CountedWait(frames). Music: EventCmd_SetSlotRecord(song), EventCmd_ActivateSlotParam(volume step).
- V (data): after a page with a choice EventCmd_JumpIfVarEqual(step, n) tests event variable 24 (NovelScreen_OnAction writes the line chosen there, 0 first).
- V (data): a book ends with EventCmd_Stop.

## Open questions

None recorded.
