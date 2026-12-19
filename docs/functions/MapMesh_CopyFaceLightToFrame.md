# MapMesh_CopyFaceLightToFrame

- **Address:** `0x14024B6D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_CopyFaceLightToFrame(void)`
- **Callers:** SceneColourPair_WriteVertexColours (at the end of each frame)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the light of the map's own group's faces from the draw frame MapMesh_ResetFaceLight wrote into the frame being drawn, for the copies still pending.

## Behavior

- V: the source frame is qword_142FF9CA8 (the frame MapMesh_ResetFaceLight ran on), the target the current one (qword_140DE2BC8).
- V: word 0 of dword_142FF88B8 = 2: for each textured triangle and quad of group 0 (0 to the counts of the first group record, qword_14114B1E8) the light word +22 of the draw record, and for a face whose flag word is not negative its corners' colour dwords; word 1 = 1: the light word only; word_142FF88BC = 3: the corners' colour bytes. Each copy clears its own flag.
- V: the faces of groups 1 to 8 are not copied.

## Referenced by

- Observed behaviours: [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md)

## Open questions

None recorded.
