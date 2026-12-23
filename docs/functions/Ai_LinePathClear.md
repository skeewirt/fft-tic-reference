# Ai_LinePathClear

- **Address:** `0x140312D4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_LinePathClear(void *path)`
- **Callers:** Ai_TryTargetTile, sub_140312ED0
- **Callees:** ProjectilePath_HitTest

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks the straight segment from the user to the target and tells whether no obstacle unit is hit.

## Behavior

- V: steps along the segment and tests each point against the obstacle list with ProjectilePath_HitTest; returns 1 when clear.
- V (read 2026-12-23): the arguments are the way (three dwords: x, height, z), the start (three words), the length and the obstacle list; it takes length / 0x2000 steps of two units each (28 a tile), the first one two units from the start, and stops at the first point ProjectilePath_HitTest calls a hit.
- V (read 2026-12-23): it leaves the number of steps taken / 4 in dword_14186D770, the last point in qword_1437A5C38 and the last step in xmmword_1437A5C28.

## State touched

- Calls: [ProjectilePath_HitTest](ProjectilePath_HitTest.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md)

## Notes

Name is ours.

## Open questions

None recorded.
