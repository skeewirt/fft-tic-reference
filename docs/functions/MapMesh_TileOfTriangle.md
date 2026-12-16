# MapMesh_TileOfTriangle

- **Address:** `0x1400D9F88`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_TileOfTriangle(void *mesh, void *view, int face, short *y, short *level, short *x, int a7, int a8)`
- **Callers:** TileOverlay_Rebuild, TileOverlay_RefreshMarks
- **Callees:** MapMesh_PickLevel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tile (x, y, level) a triangle of the map mesh belongs to.

## Behavior

- V: the face's tile word, when it is not -2 (0xFFFE), holds it: x in the high byte, y in bits 1..7, the level in bit 0.
- V: without one the tile is the middle of the corners divided by 28, and the level is MapMesh_PickLevel's.

## State touched

- Calls: [MapMesh_PickLevel](MapMesh_PickLevel.md)

## Referenced by

- Called by: [TileOverlay_RefreshMarks](TileOverlay_RefreshMarks.md)

## Open questions

None recorded.
