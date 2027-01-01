# NovelReader_StateLoad

- **Address:** `0x1401E13EC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void NovelReader_StateLoad(void *reader, int phase, const void *time)`
- **Callers:** the reader's state table
- **Callees:** EventCmd_StartBookScript, NovelReader_SetState, UIAddon_LoadByRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The book reader's loading state: makes the page's screen and starts the book's script.

## Behavior

- V: enter: the screen of layout row 199. Each frame: once the screen and the sounds are there, the book's number (reader +80) goes to word 0x140D8DBA4; without the resume flag (reader +64 bit 0) the book's 56-byte record at 0x1411A7560 is set back; EventCmd_StartBookScript(0).
- V: the write is not checked: a book number above 4 writes past the five records.
- V: a record set back: words -1 at +26 and +30..+38, dwords 0 at +12, +18, +42 and +52, word 0 at +50, dword 48 at +22.

## State touched

- Calls: [EventCmd_StartBookScript](EventCmd_StartBookScript.md), [NovelReader_SetState](NovelReader_SetState.md), [UIAddon_LoadByRow](UIAddon_LoadByRow.md)

## Notes

Name is ours (was sub_1401E13EC).

## Open questions

None recorded.
