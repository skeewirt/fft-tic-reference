# WorldMap_TravelOrStartEvent

- **Address:** `0x140247E8C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 WorldMap_TravelOrStartEvent(unsigned int from, int to)`
- **Callers:** WorldMap_ScreenInput (three sites)
- **Callees:** SettlementEvent_EvaluateConditions, EventId_IsContinuousBattle, ContinuousBattle_Begin, SortieConfirm_GetRow, WorldMap_StartEventHere, EventVar_Write, WorldRoute_Search, WorldWalk_StartSegment

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The world map's travel command: starts the story event waiting where Ramza stands when the destination is that location, else plans and starts the walk to the destination.

## Behavior

- V: asks the current location's settlement conditions with mask 8. With an event answered (not 580) and to == from: a continuous-battle event (EventId_IsContinuousBattle) goes to ContinuousBattle_Begin, any other to SortieConfirm_GetRow(2, event) and WorldMap_StartEventHere(0); it returns 0.
- V: otherwise it asks mask 64 (an event variable write), searches the route (WorldRoute_Search) and starts the walk's first stretch (WorldWalk_StartSegment).

## State touched

- Calls: [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [EventId_IsContinuousBattle](EventId_IsContinuousBattle.md), [ContinuousBattle_Begin](ContinuousBattle_Begin.md), [SortieConfirm_GetRow](SortieConfirm_GetRow.md), [WorldMap_StartEventHere](WorldMap_StartEventHere.md), [EventVar_Write](EventVar_Write.md), [WorldRoute_Search](WorldRoute_Search.md), [WorldWalk_StartSegment](WorldWalk_StartSegment.md)

## Referenced by

- Observed behaviours: [WorldMapEventPutOff](../behaviors/WorldMapEventPutOff.md)

## Notes

Was sub_140247E8C. Read up to the start of the walk; the branch that refuses a walk (ConfirmWindow_ShowHide) was not followed.

## Open questions

? what the refused-walk branch shows.
