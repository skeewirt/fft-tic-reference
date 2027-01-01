# NovelReader_SetState

- **Address:** `0x1401E2774`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void NovelReader_SetState(void *machine, unsigned int state)`
- **Callers:** NovelReader_Open, the state functions, sub_14017DD1C
- **Callees:** the states' functions

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Changes the book reader's state.

## Behavior

- V: the machine lies at reader +16: owner, the state's function (+8, with an offset at +16), the lookup (+24), the state's number (+32, reader +48: 0 = no book is open).
- V: calls the old state's function with phase 2 (leave), looks the new one up and calls it with phase 0 (enter); phase 1 runs each frame.
- V: 2 the fade before a book, 3 loading (NovelReader_StateLoad), 1 a pause of 1.5 s, 4 reading (NovelReader_StateRead), 5 and 6 leaving, 7 after the last page.

## Referenced by

- Called by: [NovelReader_StateLoad](NovelReader_StateLoad.md), [NovelReader_StateRead](NovelReader_StateRead.md), [NovelScreen_OnAction](NovelScreen_OnAction.md)

## Notes

Name is ours (was sub_1401E2774).

## Open questions

None recorded.
