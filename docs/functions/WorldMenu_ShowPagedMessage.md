# WorldMenu_ShowPagedMessage

- **Address:** `0x1403460C8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMenu_ShowPagedMessage(int message, __int64 unused)`
- **Callers:** sub_14033F8C0 (settlement opcode 29, message = word + 22528)
- **Callees:** EventText_FindMessage, sub_1402D8E64, WorldMenu_AllocOverlayRecord, PagedText_Init

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens a paged message window of the old world menu for an event text id and pushes it as screen kind 51.

## Behavior

- V: finds the text (EventText_FindMessage), measures it (sub_1402D8E64: width and line count, lines capped at 4), allocates an overlay record (WorldMenu_AllocOverlayRecord) and fills the paged text block at xmmword_140D49580 (message id at dword_140D495B4, position from the width and lines), then PagedText_Init.
- V: sets bits 0x8002000 of dword_141D32E14 and pushes screen kind 51 onto the menu stack (dword_140D4C948[depth], depth dword_140D8DBA0).

## State touched

- Calls: [EventText_FindMessage](EventText_FindMessage.md), [WorldMenu_AllocOverlayRecord](WorldMenu_AllocOverlayRecord.md), [PagedText_Init](PagedText_Init.md)

## Referenced by

- Called by: [WorldMap_StartAfterSetUp](WorldMap_StartAfterSetUp.md)

## Notes

Name is ours (was sub_1403460C8).

## Open questions

? whether Enhanced ever shows this window.
