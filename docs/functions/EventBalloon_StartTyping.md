# EventBalloon_StartTyping

- **Address:** `0x1402F0E04`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventBalloon_StartTyping(void *record)`
- **Callers:** EventMessage_ShowBalloon, sub_1402DA018
- **Callees:** Str_Format, sub_1402F0F9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the typing of a balloon record (EventBalloonRecord).

## Behavior

- V: the whole line is put in the display buffer wrapped in <invisible> and </invisible>, the typed position is set past the leading tags.

## State touched

- Calls: [Str_Format](Str_Format.md)

## Open questions

None recorded.
