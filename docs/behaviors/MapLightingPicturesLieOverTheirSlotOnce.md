# MapLightingPicturesLieOverTheirSlotOnce

- **Kind:** observed behaviour
- **Scope:** engine (how a map's faces are drawn)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapMeshFile](../formats/MapMeshFile.md), [NxdDataRefinedBgTextureRow](../structs/NxdDataRefinedBgTextureRow.md), [MapMesh_DrawTexturedQuads](../functions/MapMesh_DrawTexturedQuads.md), [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The second picture of a map's texture slot, its lighting picture, has coordinates of its own: the first is repeated over the faces as the mesh file says, the second lies over the slot's coordinates once. So a ground of one repeated picture can have a shadow in one place.

## Behavior

- V (the map's pixel shader): the colour picture is read at the first two texture coordinates, the lighting picture at the other two. The result is 2 x colour x lighting, at most 1, times the face's light: 128 in a lighting picture changes nothing.
- V (data): stock maps repeat a colour picture up to 12 times (the repeats of the mesh file) while the texture points stay within 0 to 1.
- V (seen live 2026-12-17): on a map whose ground is one picture repeated 14 times, a lighting picture with the shadows of trees, a wall and a bridge lay over the ground once and in place, by day and at night.
- V (seen live): nothing on a map throws a shadow by itself. The stock maps have theirs painted into these pictures.

## Open questions

None recorded.
