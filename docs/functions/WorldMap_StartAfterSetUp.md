# WorldMap_StartAfterSetUp

- **Address:** `0x14033F8C0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `unsigned int WorldMap_StartAfterSetUp(void)`
- **Callers:** WorldMap_InitLocations
- **Callees:** EventVar_Write, WorldMap_BeginAction, SettlementEvent_EvaluateConditions, WorldMenu_ShowPagedMessage, WorldMap_RunSettlementActions, EventTask_Start, sub_1403793DC, sub_14034004C, Tavern_Open, sub_1400FF714, sub_14033FDAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The last step of setting up the world map: serves the requests that two flag words hold, or, with none, looks for a message or an action at the party's place.

## Behavior

- V: bit 0x200 of dword 0x1437FC2C0: event variable 35 is put back, WorldMap_BeginAction, sub_14034004C(545) and Tavern_Open: the map comes up with the tavern open. Seen live 2026-12-31 with the bit set while a battle was left.
- V: of dword 0x141D32E14, bit 0x40000 pushes menu kind 1 and starts event task 8 on the world-menu table of the language; bits 0x200000, 0x80000 and 0x20000000 call sub_1403793DC with 45, 43 and 28.
- V: with none of them, SettlementEvent_EvaluateConditions(mask 16): a hit shows the message word + 22528 (WorldMenu_ShowPagedMessage), otherwise WorldMap_RunSettlementActions runs.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [WorldMap_BeginAction](WorldMap_BeginAction.md), [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [WorldMenu_ShowPagedMessage](WorldMenu_ShowPagedMessage.md), [WorldMap_RunSettlementActions](WorldMap_RunSettlementActions.md), [EventTask_Start](EventTask_Start.md), [sub_1403793DC](sub_1403793DC.md), [sub_14034004C](sub_14034004C.md), [Tavern_Open](Tavern_Open.md), [sub_14033FDAC](sub_14033FDAC.md)

## Notes

The bits are tested in the high half of the loaded words (bit tests, not whole immediates).

## Open questions

? what sub_1403793DC does with 28, 43 and 45.
