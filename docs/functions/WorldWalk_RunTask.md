# WorldWalk_RunTask

- **Address:** `0x1402482F8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldWalk_RunTask(void)`
- **Callers:** sub_140246C04 (calls it once; it is also in a function table at 0x143D386F8)
- **Callees:** WorldWalk_StartSegment, WorldMapAgent_IsMapShown, WorldMapScreen_StepRouteWalk, EventVar_Write, SettlementEvent_EvaluateConditions, SortieConfirm_Open, WorldEncounter_Roll, WorldEncounter_StartBattle, ContinuousBattle_Begin

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The per-frame task of a world-map walk along roads: advances the step counter, places the figure between the two end points of the stretch, loads the next stretch and ends the walk at the last one.

## Behavior

- V: does nothing unless bit 0 of the walk state's flag dword is set.
- V: while the world-map screen is shown, the screen's own route walker (WorldMapScreen_StepRouteWalk) drives the walk and the step counter is set to the stretch length when it reports done; while the screen is not shown, the counter (+16) grows by 1 per frame and the segment index (+8) advances only then.
- V: the figure position = start + (end - start) x counter / length (x and y separately, through the stretch's start (+128) and end (+136) points and the length at +20), written to the figure state (qword_140D493F0); the figure flags (qword_140D493E0) get bit 0 (position changed).
- V: when the counter reaches the length: the segment index grows by 1 and, if it is below the segment count (+12), WorldWalk_StartSegment loads the next stretch (figure flag bit 1 set, heading taken from +112).
- V: at the last stretch the walk ends: the calendar step runs, the figure state takes the end point and the destination location (also written to event variable 49), the settlement events of the destination are evaluated (masks 8 and 64: start an event, write an event variable), then a battle sortie, a random encounter roll or the arrival is handled.

## State touched

- Calls: [WorldWalk_StartSegment](WorldWalk_StartSegment.md), [WorldMapAgent_IsMapShown](WorldMapAgent_IsMapShown.md), [WorldMapScreen_StepRouteWalk](WorldMapScreen_StepRouteWalk.md), [EventVar_Write](EventVar_Write.md), [SettlementEvent_EvaluateConditions](SettlementEvent_EvaluateConditions.md), [SortieConfirm_Open](SortieConfirm_Open.md), [WorldEncounter_Roll](WorldEncounter_Roll.md), [WorldEncounter_StartBattle](WorldEncounter_StartBattle.md), [ContinuousBattle_Begin](ContinuousBattle_Begin.md)
- Reads: [g_WorldWalkState](../globals/g_WorldWalkState.md)
- Writes: [g_WorldWalkFigure](../globals/g_WorldWalkFigure.md)

## Referenced by

- Appears in flows: [WorldMapWalkAlongARoad](../flows/WorldMapWalkAlongARoad.md), [WorldMapWalkAlongARoad](../flows/WorldMapWalkAlongARoad.md)

## Notes

Read through the decompilation; the end-of-walk branches (sortie, encounter, arrival) were followed only as far as the calls above. Position state: dword_140D8DBB0 (walker), qword_140D493E0 / qword_140D493F0 (figure).

## Open questions

? the details of the arrival branches.
