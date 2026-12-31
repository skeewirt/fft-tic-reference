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
- V: it tests a point every 2 units along the line in space; a quarter of the count goes to dword_14186D770, the steps of a flight of 8 units each.

## State touched

- Calls: [ProjectilePath_HitTest](ProjectilePath_HitTest.md)

## Referenced by

- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [ProjectilePath_SolveStraight](ProjectilePath_SolveStraight.md)

## Notes

Name is ours.

## Open questions

None recorded.
