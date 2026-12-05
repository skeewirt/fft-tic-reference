# RoadPointList

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The drawn way points of one world-map road (exe.worldmap.road_point_lists, 48 pointers, roads 0..47).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="point_count"></a>`0x0` | point_count | `int16` | V | Number of points; stock = 2 x the road record's byte 0 (tbl_WorldmapRoads, 51 records; checked for all 48: 8..22 points = 4..11 pairs). |
| <a id="unused"></a>`0x2` | unused | `int16` | V | Not read (both readers take only the low half); stock 0. |
| <a id="points"></a>`0x4` | points | `int16[2][point_count]` | V | Points as (x, y) signed 16-bit pairs. |

## Behavior

- V: readers are WorldRoads_BuildMarkers (0x1403417E7; loops the 48 pointers) and WorldRoad_FindByTowns (0x140341C1E, only when the road index is below 48).
- V: the points come in pairs, the two edges of the drawn road: BuildMarkers transforms 4 points, emits a quad (sub_140340494) when any corner is on screen (x + 127 <= 0x174, y + 111 <= 0xF2), keeps the last two and reads two more. FindByTowns copies the list into word_140D4B8BA (count) and word_140D4B8BC.. (points), reversed when the road is walked from its second town (g_WorldRoadAnimFlags bit 2), and computes (road byte 0 - 1) segment lengths between point 2k and 2k + 2 (Fixed_Sqrt >> 5) into word_140D4B898[].
- I: the road record's pair count and the list's point count must agree (the distance loop uses the road record, the copy uses the list).
- I: the copy buffer leaves room for 25 points (the next referenced global is xmmword_140D4B920); stock maximum 22 (road 47).
- M: pool 0x1407B5060..0x1407B5A5C (39 lists, 8-aligned, one 268-byte hole 0x1407B589C..0x1407B59A8 holds other data) plus 9 lists among other data (0x1407B3738, 0x1407B3B88, 0x1407B3C18, 0x1407B3CA8, 0x1407B3D38, 0x1407B4638, 0x1407B46B8, 0x1407B49C8, 0x1407B4CD8: roads 37, 36, 38, 41, 40, 43, 42, 31, 32); none shared or overlapping.

## Referenced by

- Read by: [WorldRoad_FindByTowns](../functions/WorldRoad_FindByTowns.md), [WorldRoads_BuildMarkers](../functions/WorldRoads_BuildMarkers.md)

## Open questions

None recorded.
