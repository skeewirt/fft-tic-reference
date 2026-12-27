# WorldMenu_SetWindowStates

- **Address:** `0x1402D5068`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMenu_SetWindowStates(const int *control)`
- **Callers:** Tavern_TopInput, MenuCtl_Entry43, sub_140376CA8; entries 5, 43 and 58 of the table at 0x140681030
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the states of a classic menu control's two window records and one bar record, before a page is opened over it.

## Behavior

- V: the window records are 36 bytes each from 0x140D4C4B0, indexed by control[0] and control[1].
- V: record control[0]: +20 = 10, +4 = 1, +16 = 0, +12 = 0. Record control[1]: +20 = 6.
- V: the 56-byte record control[2] from 0x140D4B9B0: +20 = 2.
- I: the values select the animation each window plays.

## Notes

Was sub_1402D5068.

## Open questions

? what the values 10, 6 and 2 show.
