# NovelScreen_OnAction

- **Address:** `0x14017DD1C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 NovelScreen_OnAction(void *agent, void *screen, int action, unsigned int value)`
- **Callers:** a vtable slot; no direct call
- **Callees:** SceneVar_Write, NovelReader_SetState, NovelScreen_ShowBook, Input_PauseFor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out what the player does on a book's page.

## Behavior

- V: 0 leaves the book (state 6). 1 closes the question. 2 is a choice: value (0 = the first line) goes to event variable 24, the choices are hidden and the page is over. 4 keeps value at reader +420. 65537: the layout is there, NovelScreen_ShowBook.

## State touched

- Calls: [SceneVar_Write](SceneVar_Write.md), [NovelReader_SetState](NovelReader_SetState.md), [NovelScreen_ShowBook](NovelScreen_ShowBook.md), [Input_PauseFor](Input_PauseFor.md)

## Notes

Name is ours (was sub_14017DD1C).

## Open questions

None recorded.
