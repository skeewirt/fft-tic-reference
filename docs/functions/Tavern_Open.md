# Tavern_Open

- **Address:** `0x1402D4A3C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Tavern_Open(void)`
- **Callers:** WorldMap_StartAfterSetUp, sub_14033F8C0, sub_1403465B4
- **Callees:** WorldMenu_SetRecordsFrozen, Guide_TryAutoShow, Tavern_Say, TavernMenu_BuildItems, EventVar_Read, EventTask_Start, EventThread_Yield, EventThread_PumpAudioWhileBusy, sub_14033F7B0, sub_140260688, PanzerText_Open, sub_1400EDEE0, sub_1400EDD30, sub_1402CD758, sub_1402D5754, sub_14033EA08, sub_14034394C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the tavern from the town: the screen, its music, the greeting and the top page's input step.

## Behavior

- V: unfreezes the world menu records, opens text archive entry 0x796 and waits, yielding the event thread, until the tavern screen is ready (vtable slot 32).
- V: event variable 105 picks the music: 1 gives track 22, 2 track 23, else 0.
- V: starts event task 14, says line 47110 (Tavern_Say), builds the top menu's rows (TavernMenu_BuildItems) and pushes classic menu control kind 5 (Tavern_TopInput).

## State touched

- Calls: [WorldMenu_SetRecordsFrozen](WorldMenu_SetRecordsFrozen.md), [Guide_TryAutoShow](Guide_TryAutoShow.md), [Tavern_Say](Tavern_Say.md), [TavernMenu_BuildItems](TavernMenu_BuildItems.md), [EventVar_Read](EventVar_Read.md), [EventTask_Start](EventTask_Start.md), [EventThread_Yield](EventThread_Yield.md), [EventThread_PumpAudioWhileBusy](EventThread_PumpAudioWhileBusy.md), [PanzerText_Open](PanzerText_Open.md)

## Referenced by

- Called by: [WorldMap_StartAfterSetUp](WorldMap_StartAfterSetUp.md)

## Notes

Was sub_1402D4A3C.

## Open questions

None recorded.
