# MapCornerPatchLists

- **Kind:** observed behaviour
- **Scope:** engine (battle map loader)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [MapMesh_ApplyCornerPatches](../functions/MapMesh_ApplyCornerPatches.md), [MapMesh_CopyCornerPatch](../functions/MapMesh_CopyCornerPatch.md), [MapCornerPatchRecord](../structs/MapCornerPatchRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The table battle.scripted_actor_presets is not a unit preset list: it is the corner weld list of battle map 50, and the map loader applies the list of the loaded map (maps 22, 27, 30, 47 and 50 have one).

## Behavior

- V: the list is picked by g_CurrentMapId (the battle map id, not a scene id): 22 -> 0x14068B920, 27 -> 0x14068B850, 30 -> 0x14068B8A0, 47 -> 0x14068B7A0, 50 -> 0x14068B800 (the table), any other map -> 0x1406879B8 (first qword 0 = an empty list) (0x14034804B..0x140348070).
- V: each list is record pointers ended by a null pointer (0x1403481D6..0x1403481DC); the map loader (MapBlock_LoadTask) calls the applier after the map's resources.
- M: pool 0x14068B790..0x14068B930 holds the 15 records and the 4 other lists interleaved; records are only reached through the lists and none is shared between maps.

## Open questions

? how the welds show on the map.
