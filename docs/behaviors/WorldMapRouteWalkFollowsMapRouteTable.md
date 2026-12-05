# WorldMapRouteWalkFollowsMapRouteTable

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMapScreen_StepRouteWalk](../functions/WorldMapScreen_StepRouteWalk.md), [WorldMapScreen_SetRoute](../functions/WorldMapScreen_SetRoute.md), [Town_GetMapPosition](../functions/Town_GetMapPosition.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

When the player walks to a place on the world map, the marker follows the waypoints of the route's MapRouteTable rows, at a fixed speed, and the last waypoint is replaced by the destination town's own position.

## Behavior

- V: MapRouteTable (98) is keyed by (route id, waypoint index 0..n-1); +4 and +8 are the waypoint's x and y in world-map pixels as integers, read as floats; +0 is not read. Only WorldMapScreen_StepRouteWalk reaches the table.
- V: the route id is the key of the Route table (97); the walk starts at waypoint 1 (waypoint 0 is the start town's position), or from the other end when the reverse byte is set.
- V: the last waypoint is not read from the row: the target is the destination town's Town map_x / map_y.
- V: each frame the marker covers the frame time times 425.0 map pixels, taking the waypoints in turn; the heading in degrees goes to the agent with event 107; at the end the screen's current location becomes the destination.

## Open questions

? what the walk's state 1 waits for (sub_14015D8DC).
