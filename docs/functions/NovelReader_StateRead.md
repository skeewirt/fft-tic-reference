# NovelReader_StateRead

- **Address:** `0x1401E1618`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void NovelReader_StateRead(void *reader, int phase, const void *time)`
- **Callers:** the reader's state table
- **Callees:** EventCmd_Run, NovelReader_SendReadThrough, NovelReader_SetState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The book reader's reading state: runs the book's script each frame.

## Behavior

- V: each frame EventCmd_Run; when it returns 0 (the script stopped) NovelReader_SendReadThrough. With flag 4 of reader +64 then set, the state goes to 7 and the book's record is set back as NovelReader_StateLoad does: no bookmark is left.

## State touched

- Calls: [EventCmd_Run](EventCmd_Run.md), [NovelReader_SendReadThrough](NovelReader_SendReadThrough.md), [NovelReader_SetState](NovelReader_SetState.md)

## Notes

Name is ours (was sub_1401E1618).

## Open questions

None recorded.
