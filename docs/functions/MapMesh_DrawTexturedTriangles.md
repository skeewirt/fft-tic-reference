# MapMesh_DrawTexturedTriangles

- **Address:** `0x140346728`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapMesh_DrawTexturedTriangles(void *ctx, void *out, short yaw, long a4, int view)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** sub_14027A46C, MapMesh_NodeIsInvisible, MapMesh_NodeMode, sub_14024915C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the visible textured triangles of the battle map into the frame's draw data.

## Behavior

- V: a face is left out when its visibility word has the bit 4 << (((yaw - 1) >> 9) & 7): one bit for each eighth of a turn of the camera.
- V: a face whose part is invisible (MapMesh_NodeIsInvisible) is left out too.
- V: a face with bit 0 of its flag word is drawn with its normals, so the shader lights it; one without is drawn with its own corner colours.

## State touched

- Calls: [MapMesh_NodeIsInvisible](MapMesh_NodeIsInvisible.md), [MapMesh_NodeMode](MapMesh_NodeMode.md)

## Referenced by

- Observed behaviours: [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md), [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md), [MapFacesHideByTheCamerasEighth](../behaviors/MapFacesHideByTheCamerasEighth.md), [MapLightingPicturesLieOverTheirSlotOnce](../behaviors/MapLightingPicturesLieOverTheirSlotOnce.md), [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)
- Reads file formats: [MapMeshFile](../formats/MapMeshFile.md)

## Notes

MapMesh_DrawTexturedQuads is the same for quads; sub_140347764 and sub_140347B8C take the faces without a picture.

## Open questions

None recorded.
