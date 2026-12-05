# WorldRoads_BuildMarkers

- **Address:** `0x140341788`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldRoads_BuildMarkers(void *screen)`
- **Callers:** sub_140246A14, sub_140246C04, sub_1402CD448
- **Callees:** EventVar_Read, Math_RotateTranslateVector, sub_140340494

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the drawable marker points of every open road on the world map.

## Behavior

- V: loops over the 48 entries of the road point list table (0x140684B50), from event variable 556: a road is drawn only when its event variable is set.
- V: for each point of the road's list (a signed 16-bit x, y pair; list = count, 2 unused bytes, points: RoadPointList) converts it to a screen position with Math_RotateTranslateVector (z = 0), keeps the last two points and reads two more; when any of the four corners is on screen (x + 127 <= 0x174, y + 111 <= 0xF2) it emits one quad with sub_140340494.
- V (seen live 2026-12-04): it runs every frame on the world map, but with it returning at once a freshly loaded world map drew the same roads.
- V: does nothing when a world-map flag (bit 5 of the world state dword) is set.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md)
- Reads: [RoadPointList](../structs/RoadPointList.md)

## Referenced by

- Observed behaviours: [ClassicDrawingPathIsNotShownInEnhanced](../behaviors/ClassicDrawingPathIsNotShownInEnhanced.md)
- Reads tables: [RoadPointLists](../tables/RoadPointLists.md)

## Notes

Read in full.

## Open questions

?: the visible area bounds used for the test.
