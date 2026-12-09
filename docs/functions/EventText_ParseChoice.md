# EventText_ParseChoice

- **Address:** `0x1402F0CF4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char *EventText_ParseChoice(void *record, const char *text)`
- **Callers:** EventMessage_ShowBalloon (two sites), sub_1402DA018 (two sites)
- **Callees:** sub_14002620C, sub_1400796D0, strstr

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a dialogue line into a text record and finds its choice: whether it has one and on which lines it starts and ends.

## Behavior

- V: copies the text twice into the record (at +0 and at +520, each with a 520-byte bound) and stores the length of the second copy at +1568.
- V: looks for the tags `<cursor>` and `<cursorend>` in the copy at +520; with both present it sets byte +1584 to 1, counts the newline bytes before `<cursor>` into dword +1576 (the first option line) and the newline bytes before `<cursorend>` into dword +1580 (the last option line); with either missing it clears byte +1584.
- V: the count walks the text one character at a time with sub_1400796D0 and adds one for each character that is a newline byte, so the number of options is the last line minus the first plus one, with no upper bound.
- V (seen live 2026-12-09): a line with `<cursor>` and three numbered lines gave the event window first option 0 and last option 2.
- V (seen live 2026-12-09, a trace of both): it runs for every dialogue line, choice or not, in the same frame as and just before EventWindow_LayoutBalloon lays the line's balloon out, so the copy at record +520 is the line the balloon is about to show.

## State touched

- Calls: [sub_14002620C](sub_14002620C.md)

## Referenced by

- Called by: [EventMessage_ShowBalloon](EventMessage_ShowBalloon.md)
- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_1402F0CF4.

## Open questions

? what the two copies are used for apart from the choice scan.
