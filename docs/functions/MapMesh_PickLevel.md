# MapMesh_PickLevel

- **Address:** `0x1400D9F08`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapMesh_PickLevel(void *mesh, short *point)`
- **Callers:** MapMesh_TileOfTriangle, MapMesh_TileOfQuad
- **Callees:** sub_140262808

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells which level of a tile a point of the map belongs to, for a face that names no tile.

## Behavior

- V: asks the height of both levels at the point. With an upper tile at or below the point's y it compares: the level whose height is nearer, the upper one when only it fits.

## State touched

- Calls: [sub_140262808](sub_140262808.md)

## Referenced by

- Called by: [MapMesh_TileOfQuad](MapMesh_TileOfQuad.md), [MapMesh_TileOfTriangle](MapMesh_TileOfTriangle.md)

## Open questions

None recorded.
