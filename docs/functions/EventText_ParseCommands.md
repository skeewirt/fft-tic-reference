# EventText_ParseCommands

- **Address:** `0x1401E226C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventText_ParseCommands(void *window, void *text)`
- **Callers:** sub_1401E198C, sub_1401E2014
- **Callees:** sub_140025C74, sub_14002620C, sub_1400769EC, sub_1400796D0, sub_1400FE560, sub_1401E25CC, sub_1401E29F8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Scans an event window's text for command tags (<name>, <name=value>, <name(...)>), records the ones with a meaning for the window and cuts them out of the text.

## Behavior

- V: a tag's name is compared with the eight words of the event window word list (0x140671FD0, end bound qword_140672010) by exact string compare, in order; the index of the word is its meaning (EventWindowCommandWords).
- V: index 3 clears flag bit 1 of the window (+176); while bit 1 is set every other tag is dropped. Index 7 emits a newline. Index 2 sets bits 0 and 1 and is also recorded.
- V: the indexes 0, 1, 2, 4, 5, 6 push a 12-byte record {text offset, value, index} into the vector at +112 / +120; a matched tag is skipped by the copy; an unknown tag is copied through with the text.
- V: a book's page offers a choice with <cursor>1. ...<newline>2. ...<cursorend><forced>; the lines are the choices.

## State touched

- Calls: [sub_14002620C](sub_14002620C.md)
- Writes: [EventWindowCommandRecord](../structs/EventWindowCommandRecord.md)

## Referenced by

- Called by: [NovelReader_HistoryText](NovelReader_HistoryText.md)
- Observed behaviours: [ClassicDrawingPathIsNotShownInEnhanced](../behaviors/ClassicDrawingPathIsNotShownInEnhanced.md), [EventAndTextTagStringsAreShared](../behaviors/EventAndTextTagStringsAreShared.md)
- Resolves registries: [EventWindowCommandWords](../registries/EventWindowCommandWords.md)

## Notes

Name is ours. The word strings are shared with the text manager's tag names (see the behaviour EventAndTextTagStringsAreShared).

## Open questions

None recorded.
