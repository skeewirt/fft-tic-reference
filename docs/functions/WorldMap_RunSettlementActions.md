# WorldMap_RunSettlementActions

- **Address:** `0x1402D05A0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_RunSettlementActions(void)`
- **Callers:** WorldMap_StartAfterSetUp, WorldMap_OnBecomeTop
- **Callees:** SettlementEvent_EvaluateConditions, WorldMap_StartRoadAnimation, WorldMap_OpenBaseForTown, WorldMap_MoveCursorToTown, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Evaluates the current town's settlement conditions with mask 0x1F80 and runs the first action found; when none, shows the automatic guides.

## Behavior

- V: the masks and their actions: 0x1000 -> the map agent's +3316 = CC[0] and evaluate again; 0x80 / 0x100 -> WorldMap_StartRoadAnimation(CC[0], D0, is 0x100); 0x400 / 0x800 -> WorldMap_OpenBaseForTown(CC[0], is 0x800); 0x200 -> WorldMap_MoveCursorToTown(CC[0] or the current town).
- V: when no action is found and the map is shown, it checks the agent's road list (+2472..+2492, 47 = none) and otherwise shows the automatic guides 100, 101, 116, 117, 234, 229 (situation counter +32 >= 10) and 232.

## State touched

- Calls: [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [WorldMap_StartRoadAnimation](WorldMap_StartRoadAnimation.md), [WorldMap_OpenBaseForTown](WorldMap_OpenBaseForTown.md), [WorldMap_MoveCursorToTown](WorldMap_MoveCursorToTown.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)

## Referenced by

- Appears in flows: [WorldMapRoadOpenOrClose](../flows/WorldMapRoadOpenOrClose.md)
- Called by: [WorldMap_OnBecomeTop](WorldMap_OnBecomeTop.md), [WorldMap_StartAfterSetUp](WorldMap_StartAfterSetUp.md)
- Observed behaviours: [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md), [StockTown22Entry11WritesVariable0](../behaviors/StockTown22Entry11WritesVariable0.md)
- Resolves registries: [SettlementConditionOpcodes](../registries/SettlementConditionOpcodes.md)

## Notes

The masks 0x80, 0x200, 0x400 and 0x1000 are tested in the combined result word (the mask 0x1F80 is the immediate) and each selects a branch. Other callers that act on the result: WorldMap_TravelOrStartEvent and sub_1402482F8 (mask 8: the event CC[0] is started unless it is 580; mask 64: EventVar_Write(CC[0], D0)), sub_14015B970 (mask 8). Others were not followed.

## Open questions

None recorded.
