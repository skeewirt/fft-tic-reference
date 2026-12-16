# MapMesh_ApplyCornerPatches

- **Address:** `0x140348038`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long MapMesh_ApplyCornerPatches(void)`
- **Callers:** MapBlock_LoadTask (map loader)
- **Callees:** sub_140347FE8 (MapMesh_CopyCornerPatch)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the loaded battle map's corner weld list: each record welds a corner of a map quad to a vertex of a map triangle and hides that triangle.

## Behavior

- V: the list is chosen by the battle map id g_CurrentMapId (22, 27, 30, 47 and 50 each have one, an empty default list otherwise); each list is record pointers ended by a null pointer.
- V: per record (four 32-bit words: quad index, corner, triangle index, vertex) the two 184-byte quad records of the quad get the triangle vertex's u / v at the corner, the quad vertex tables take the triangle vertex's words, and the triangle's flag word is set to -1, which the per-triangle passes skip.

## State touched

- Calls: [MapMesh_CopyCornerPatch](MapMesh_CopyCornerPatch.md)
- Reads: [MapCornerPatchRecord](../structs/MapCornerPatchRecord.md)

## Referenced by

- Observed behaviours: [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md), [MapCornerPatchLists](../behaviors/MapCornerPatchLists.md), [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md)
- Reads tables: [ScriptedActorPresets](../tables/ScriptedActorPresets.md)

## Notes

Structure: MapCornerPatchRecord; behaviour: MapCornerPatchLists.

## Open questions

?: how the welds show on the stock maps.
