# EventBalloon_TypeStep

- **Address:** `0x1402F0E68`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventBalloon_TypeStep(void *record)`
- **Callers:** EventMessage_ShowBalloon, sub_1402DA018
- **Callees:** sub_1402F0F9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One step of the typing of a balloon record.

## Behavior

- V: advances by one UTF-8 character or one whole non-icon tag (an icon tag counts as a character).
- V: rebuilds the display buffer of 520 bytes as the typed part followed by the rest wrapped in <invisible>, with bounded appends.
- I: from the sizes, a line above about 496 bytes loses the closing tag and its tail.
- V: called at two kinds of places: once a letter while the line is typed (0x140222F5A for scenes and battles, 0x1402DA723 for the world map), and in a loop that finishes the line at once after a press or in fast-forward. Neither plays a sound.

## Open questions

None recorded.
