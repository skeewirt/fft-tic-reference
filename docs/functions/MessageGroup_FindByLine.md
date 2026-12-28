# MessageGroup_FindByLine

- **Address:** `0x1401DF084`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int32_t *MessageGroup_FindByLine(void *manager, int32_t line)`
- **Callers:** EventBalloon_MeasureWidth, EventMessage_Task, EventMessage_Scripted, sub_1402D9490
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The group of dialogue lines that share one balloon, by any of its lines.

## Behavior

- V: walks the list at +24 of the manager (g_MessageGroupManager); a node holds 16 pairs of 8 bytes from +20, the first dword of each a line's number (-1 = no more), and a byte at +148.
- V: answers the address of the pairs of the first node that holds the line, or null.
- V: EventBalloon_MeasureWidth takes the widest line of the group as the balloon's width; EventMessage_Task and EventMessage_Scripted look whether a line follows in the group.

## Referenced by

- Called by: [EventBalloon_MeasureWidth](EventBalloon_MeasureWidth.md)

## Notes

Name is ours; the manager's class is ffto::Game::Message::MessageGroupManager (its type name in the executable).

## Open questions

None recorded.
