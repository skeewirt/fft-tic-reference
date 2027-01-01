# EventCmd_StartBookScript

- **Address:** `0x1402F109C`
- **Area:** [Event commands](../areas/event-commands.md)
- **Prototype:** `void EventCmd_StartBookScript(short slot)`
- **Callers:** NovelReader_StateLoad, sub_140372F9C
- **Callees:** ClassicMenu_LoadPageArtPack, EventCmd_SetBackdrop, EventCmd_SetRecordOffset, EventVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts a book's script (or the first version's page script), from its record when it has one.

## Behavior

- V: the book is word 0x140D8DBA4. Below 5 the command state is its 56-byte record at 0x1411A7560 (+14 the step reached, 0 = the beginning); above, the state of a book not begun.
- V: shows again what the record names: the picture (+26), the music and the sounds (+42, +50), the timer, the hold flag; then loads the script (ClassicMenu_LoadPageArtPack) and sets flag 2 (go to the next step) for a beginning, 4 (fetch) for a step reached before.

## State touched

- Calls: [ClassicMenu_LoadPageArtPack](ClassicMenu_LoadPageArtPack.md), [EventCmd_SetBackdrop](EventCmd_SetBackdrop.md), [EventCmd_SetRecordOffset](EventCmd_SetRecordOffset.md), [EventVar_Write](EventVar_Write.md)

## Referenced by

- Called by: [NovelReader_StateLoad](NovelReader_StateLoad.md)
- Reads file formats: [BookScript](../formats/BookScript.md)

## Notes

Name is ours (was sub_1402F109C).

## Open questions

None recorded.
