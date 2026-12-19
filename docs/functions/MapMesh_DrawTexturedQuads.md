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
- V: the same visibility test. The mask 0x3FFC is put over the word, but the bit it is compared with is always one of bits 2 to 9, so bits 10 to 13 are never tested.
- V: light class 1 (byte +72 of the draw record, the normals go to the shader) for a face with bit 0 of its flag word, class 2 (the four corner colours) for one without. The 16-bit word beside it (+66) carries the highlight of the tile; on a face of class 2 its bit 2 is set.

## Referenced by

- Observed behaviours: [MapFacesHideByTheCamerasEighth](../behaviors/MapFacesHideByTheCamerasEighth.md), [MapLightingPicturesLieOverTheirSlotOnce](../behaviors/MapLightingPicturesLieOverTheirSlotOnce.md), [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)
- Reads file formats: [MapMeshFile](../formats/MapMeshFile.md)

## Open questions

None recorded.
