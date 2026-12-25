# EventText_GetLine

- **Address:** `0x1401DB0FC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `const char *EventText_GetLine(EventMessageResourceManager *m, int line)`
- **Callers:** sub_140221994, sub_140221C00, sub_1402D9490
- **Callees:** sub_1403D4534

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the text of a dialogue line from the event's current text resource (the loaded scenario text file), or null.

## Behavior

- V: takes the manager's current resource (+40); when it and its data (+32) are set, looks the line up by id in the resource's table (sub_1403D4534 on +24) and returns the entry plus the entry's dword +4 (the text's offset); otherwise null.
- V (seen live 2026-12-08, a trace over a world scene's balloon): fetched twice when the balloon opened, once returning into sub_140221994 (0x1402219E3) and once into sub_140221C00 (0x140222006), and not again while the balloon stayed up; I: sub_140221994 was itself called from sub_140221C00 (its return was not traced).
- V (seen live 2026-12-08): bytes written into the returned text right after the fetch that returns into sub_140221994 (a stop at 0x1402219E3) showed in the balloon, and the balloon was drawn wider for the wider text: the balloon is drawn and sized from this text. A text with a different value filled in at this fetch showed in a world scene's balloon and in a battle's portrait balloon.

## Referenced by

- Called by: [EventBalloon_MeasureWidth](EventBalloon_MeasureWidth.md)

## Notes

Was sub_1401DB0FC. The manager is the EventMessageResourceManager singleton (qword_143CD9DB8).

## Open questions

? what sub_1402D9490 and sub_1402DA018 show with the line (a log or a replay list).
