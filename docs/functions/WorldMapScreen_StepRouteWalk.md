# WorldMapScreen_StepRouteWalk

- **Address:** `0x14015D364`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int WorldMapScreen_StepRouteWalk(void *screen, float dt)`
- **Callers:** sub_1402482F8 (0x140248366)
- **Callees:** UITable_GetRowCount, UITable_GetRowByKeys, Town_GetMapPosition, sub_1401C95C0, sub_14015DC88, sub_14015CDC4, sub_14015D8DC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the world-map walking marker one frame along the waypoints of the current route (MapRouteTable) and ends the walk at the destination town.

## Behavior

- V: does nothing while screen +3280 is 0; state 1 waits for sub_14015D8DC and then becomes 2; state 2 walks.
- V: the waypoint count is UITable_GetRowCount(98, route id at screen +3284); the movement budget of the frame is the float argument times 425.0 (a constant in the code; I: the argument is the frame time, so 425 is the marker speed in map pixels per second).
- V: the target point is the MapRouteTable row (route, i) with +4 as x and +8 as y (floats), where i is screen +3292, or count - i - 1 when the reverse byte at screen +3296 is set; at the last index, when screen +3288 is not negative, the target is Town_GetMapPosition of that town instead of the row.
- V: it moves the marker (screen +3272 / +3276) toward the target without overshooting, subtracts the distance from the budget, calls the screen's virtual slot at +208 and the two camera-follow helpers sub_14015DC88 and sub_14015CDC4, and steps +3292 while budget remains.
- V: it then reports the heading (atan2, in degrees) through the agent's virtual slot +48 with event 107.
- V: at the end of the route it sets +3280 to 0 and copies +3288 into +3336 (the current location); it returns 0 then, else 1.

## State touched

- Calls: [UITable_GetRowCount](UITable_GetRowCount.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md), [Town_GetMapPosition](Town_GetMapPosition.md)

## Referenced by

- Called by: [WorldWalk_RunTask](WorldWalk_RunTask.md)
- Observed behaviours: [WorldMapRoadLinesArePicturesOfOneSheet](../behaviors/WorldMapRoadLinesArePicturesOfOneSheet.md), [WorldMapRouteWalkFollowsMapRouteTable](../behaviors/WorldMapRouteWalkFollowsMapRouteTable.md)

## Notes

Name is ours (was sub_14015D364). Reads MapRouteTable rows +4 and +8, Town rows +8 and +0xC (through Town_GetMapPosition) and screen +2400, +2404, +3272..+3296; writes screen +3272, +3276, +3280, +3292, +3336. Waypoint 0 is the start town's own position and is skipped (the walk starts at 1, see WorldMapScreen_SetRoute).

## Open questions

? what sub_14015D8DC waits for in state 1; ? who writes screen +3284 besides WorldMapScreen_SetRoute. I (a coincidence, not a reader): UISystemParam key 68 holds 425.0, the same value.
