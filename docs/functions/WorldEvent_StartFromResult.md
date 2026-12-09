# WorldEvent_StartFromResult

- **Address:** `0x1402481B4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 WorldEvent_StartFromResult(int index, char continuous)`
- **Callers:** WorldWalk_RunTask (the arrival), sub_1402473EC, ContinuousConfirm_OnUpdate
- **Callees:** sub_1402B8690, EventVar_Write, ClassicMenu_PushScreenWipe

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the story event a location's settlement conditions answered: writes its number to event variable 39 and pushes the screen wipe that leads into its scene.

## Behavior

- V: with continuous non-zero it first calls sub_1402B8690 and sets g_ContinuousBattleFlag to 1.
- V: clears dword_140D4C944, writes event variable 39 = the answered value dword_140D493CC[index] (the event of an opcode-25 row), then calls ClassicMenu_PushScreenWipe with the second answered value dword_140D493D0 (1 instead when the map window object's dword +64 is non-zero).
- V: clears figure flag bit 2 and the two low bits of the walk state, and stores the current location (dword_140D493E8) in the record of the screen on the menu stack.
- V (seen live 2026-12-08): reached from a walk's arrival, the scene of the answered event's scenario record loaded. A scene started under event 600 or 601, whose stock records are a battle with unit entry 550 (the unit entry table EntryNo stops at 511), crashed in SortieConfirm_GetRow (kind 3) while building the deployment.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [ClassicMenu_PushScreenWipe](ClassicMenu_PushScreenWipe.md)

## Referenced by

- Appears in flows: [WorldMapStoryEventFlow](../flows/WorldMapStoryEventFlow.md)

## Notes

Was sub_1402481B4.

## Open questions

? what sub_1402B8690 does beyond its test of event variable 508 and GlobalWork +100.
