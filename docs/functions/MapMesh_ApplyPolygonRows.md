# MapMesh_ApplyPolygonRows

- **Address:** `0x1400C9DCC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_ApplyPolygonRows(void *meshSet, int stateValue)`
- **Callers:** CharaRenderer_Update
- **Callees:** NxdTable_GetSetEntries, NxdTable_GetRowById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds the per-polygon override arrays from the RefinedBgMeshPolygon rows of the loaded map whenever the battle state value or the loaded map changed.

## Behavior

- V: runs from CharaRenderer_Update only while the mesh set holds a map id; the state value is the battle state's value in states 52, 58 and 59, else -1.
- V: clears the override arrays, takes the whole row set of the map, and for each row follows its condition id into RefinedBgMeshPolygonCond; a row whose condition does not apply, or whose condition row is absent, writes nothing; an applying row writes its 16-bit value into the array chosen by its kind code at its index of its layer.
- V: the function is entered on every frame while the mesh set holds a map id; its first test (stored map id and stored state value against the current ones) ends the call at once when neither changed, and nothing in the function reads a texture table, so a rebuild on every frame is not a consequence of missing textures.
- V: per row: the condition key is the dword +0x10 (0x1400C9EB1) into RefinedBgMeshPolygonCond; with a state value <= 0 the condition applies only when its byte +0x10 is non-zero (0x1400C9F8C), with a state value > 0 only when its +8 list (offset at +8, count at +0xC) contains the state value (base 0x1400C9F5A, count 0x1400C9F36, compare 0x1400C9F64).
- V: the kind (+4, 0x1400C9FEA) values 32, 40, 52 and 60 pick one of four per-layer 16-bit arrays at mesh +0x0000, +0x2000, +0x4000 and +0x6000; the layer (+0xC, 0x1400C9FC0) is rejected at 0x1400C9FC4 when >= 9 and strides 607784 bytes; the index (+8, 0x1400CA041) must be below the per-layer maximum; the value is the word +0x14 (0x1400CA081), stored at 2 * (layer * 0x4000 + index) from the kind's array base (0x1400CA08D). Mesh +294920 is set to 1 when anything was written.
- M: the layer column is 0 on all 4037 stock rows, so only layer 0 is exercised.

## State touched

- Calls: [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)

## Referenced by

- Appears in flows: [MapRendererBuildPath](../flows/MapRendererBuildPath.md)
- Observed behaviours: [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md), [MapRendererTableRowFallbacks](../behaviors/MapRendererTableRowFallbacks.md)

## Open questions

?: what each kind code's array does to the drawing.
