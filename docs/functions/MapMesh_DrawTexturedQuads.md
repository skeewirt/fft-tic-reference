# MapMesh_DrawTexturedQuads

- **Address:** `0x140346E7C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapMesh_DrawTexturedQuads(void *ctx, void *out, short yaw, long a4, int view)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** sub_14027A46C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the visible textured quads of the battle map into the frame's draw data.

## Behavior

- V: gets the same camera yaw as MapMesh_DrawTexturedTriangles, the quads' count and their own output range.
- V: the same visibility test, with the mask 0x3FFC on the word.

## Referenced by

- Observed behaviours: [MapFacesHideByTheCamerasEighth](../behaviors/MapFacesHideByTheCamerasEighth.md)
- Reads file formats: [MapMeshFile](../formats/MapMeshFile.md)

## Open questions

None recorded.
