# MapSquaresAreLookedForInTheMapsOwnGroup

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [TileOverlay_RefreshMarks](../functions/TileOverlay_RefreshMarks.md), [Unit_MouseHitTest](../functions/Unit_MouseHitTest.md), [SceneColourPair_WriteVertexColours](../functions/SceneColourPair_WriteVertexColours.md), [MapMesh_ResetFaceLight](../functions/MapMesh_ResetFaceLight.md), [MapMesh_CopyFaceLightToFrame](../functions/MapMesh_CopyFaceLightToFrame.md), [EventWork_RunCommand](../functions/EventWork_RunCommand.md), [MapMesh_NodeFlag16](../functions/MapMesh_NodeFlag16.md), [g_MapGroupRecords](../globals/g_MapGroupRecords.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The highlight squares of a battle map (the faces of the parts that take part in overlays and mouse picking) are looked for in the map's own group of its model only, while the map is drawn group by group: a square in a moving piece's group is drawn but gets no marks, no height and no mouse area.

## Behavior

- V: a square is a textured face whose first corner's part has the overlay flag (MapMesh_NodeFlag16, byte +0x16 of the part's RefinedBgMeshNode row); its tile is its face record's word +6 (x << 8 | y << 1 | level).
- V: TileOverlay_Rebuild (the tiles' heights from their squares), TileOverlay_RefreshMarks (each square's marks) and the one call of Unit_MouseHitTest each frame walk the faces of group 0 only: 0 to the counts of the first of g_MapGroupRecords, with group 0's model and part table.
- V: SceneColourPair_WriteVertexColours draws group 0, then each group 1 to 8 that has a model and is switched on, placed by its own matrix; the marks a square shows are words of its own face record, so the draws themselves serve any group.
- V: a group holds 4,096 corners of each kind of face, so the map's own group holds at most 1,024 textured quads and 1,365 textured triangles: squares for about 1,000 tiles, both levels together.
- V (checked over every battle map of the game with a model): every square is in the map's own group.
- V: MapMesh_ResetFaceLight and MapMesh_CopyFaceLightToFrame set and copy the light word of group 0's faces only; the colours of every face are repainted (MapMesh_SetFaceLight 148).
- V (seen live 2026-12-18, a map whose ground lies in groups 0 to 3): after a summon's field dimming the faces of every group came back to the same light as before it.
- V: event command 152 shares all faces among groups 1 to 8 in eighths and empties group 0 (EventWork_RunCommand).

## Open questions

Whether a field dimming (MapMesh_SetFaceLight, MapMesh_ResetFaceLight) leaves the faces of groups 1 to 8 with another light than group 0's: not yet seen (a summon cast on its own caster only chants, so it did not dim).
