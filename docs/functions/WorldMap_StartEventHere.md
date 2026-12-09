# WorldMap_StartEventHere

- **Address:** `0x140247E10`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 WorldMap_StartEventHere(int index)`
- **Callers:** WorldMap_TravelOrStartEvent
- **Callees:** sub_1402B8690, EventVar_Write, ClassicMenu_PushScreenWipe

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the story event waiting at the location Ramza stands on (the Progress Story command).

## Behavior

- V: calls sub_1402B8690, clears dword_140D4C944, sets g_ContinuousBattleFlag to 1, sets bit 0x10 of the current screen's flag record, writes event variable 39 = dword_140D493CC[index], pushes the screen wipe with the second answered value (ClassicMenu_PushScreenWipe), sets bit 13 of dword_141D32E14 (bts 0Dh) and clears dword_140D496C8.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [ClassicMenu_PushScreenWipe](ClassicMenu_PushScreenWipe.md)

## Referenced by

- Called by: [WorldMap_TravelOrStartEvent](WorldMap_TravelOrStartEvent.md)

## Notes

Was sub_140247E10.

## Open questions

None recorded.
