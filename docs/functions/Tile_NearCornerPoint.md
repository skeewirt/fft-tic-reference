# Tile_NearCornerPoint

- **Address:** `0x140261E28`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Tile_NearCornerPoint(const short *place, short *out, short inside)`
- **Callers:** MapFace_DepthStep, sub_140262D90, TileCursor_Draw, SceneUnit_BuildStatusIconPieces, UnitSprite_DepthSort, CursorTile_ProjectToScreen, sub_1402707A8
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the point of a tile that is nearest to the camera, some units inside its corner: the point a unit or a cursor on the tile is sorted by.

## Behavior

- V: the corner is chosen by the camera's quarter (the renderer's word +147678, bits 0xC00); out = that corner moved `inside` units into the tile on both axes, with the height less 11.
- V: every caller gives inside = 1, or 5 on a tile whose first byte has bit 0x40 (field sort_back of BattleTileRecord): what stands on such a tile counts as further from the camera.

## Referenced by

- Called by: [MapFace_DepthStep](MapFace_DepthStep.md), [SceneUnit_BuildStatusIconPieces](SceneUnit_BuildStatusIconPieces.md), [TileCursor_Draw](TileCursor_Draw.md), [UnitSprite_DepthSort](UnitSprite_DepthSort.md)
- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md)

## Open questions

None recorded.
