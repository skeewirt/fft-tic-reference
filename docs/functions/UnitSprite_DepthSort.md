# UnitSprite_DepthSort

- **Address:** `0x14026D9C8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void UnitSprite_DepthSort(void *sceneObject, ...)`
- **Callers:** sub_140207880, sub_14020BCF0, sub_14020CC50, sub_14020DC78, sub_14020E174, sub_140210AF0
- **Callees:** sub_140261F60, cos, sin, sub_1400D31CC, BattleMap_GetTileRecord, Tile_NearCornerPoint, Tile_NearSidePoint, sub_140283AB8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Computes the depth value of a unit sprite for sorting.

## Behavior

- V: for a scene object whose dword +0x15C has bit 4 set it adds the render object's byte +964 (the CharShape unknown_2d column, signed, copied there by sub_14027032C) to the unit's y before the depth value is computed.
- V: the same flag makes BattleFormation_DrawUnits use the alternate height (CharShape height_2).
- V: the key is the depth of that point (the view's depth row, renderer +147484 / +147488 / +147492 over 4096, plus +147504) divided by 4: a step of the drawing order, painted from 383 down to 0, so a larger key is farther back. Seen live 2026-12-23: a standing unit's key is 5 to 6 steps smaller than the depth of its own middle, because of the near corner.
- V: after the depth key (scene object +0x138) is computed from the camera-snapped position (words 0 / 1 / 2 from Tile_NearCornerPoint / Tile_NearSidePoint, map units, 28 per tile; 5 units inside the corner, not 1, where the tile's first byte has bit 0x40), it takes the record renderer[+148128] + 20 x slot (slot = object byte +8, the record CharaRender_LoadMapLights wrote from an EventCharaDraw row): when its dword 4 is non-zero and position word 0 lies within dwords 0..1 and word 2 within dwords 2..3, it adds dword 4 to the key (0x14026DE4A..0x14026DE76).
- V (2026-12-26): the row is found by the unit's drawing slot with no test of the number (block [renderer + 0x242A0] + 20 x slot); a bias other than 0 is added when the point's x and z lie in the box, its edges included (0x14026DE5B..0x14026DE76).
- I (2026-12-26): a larger depth is farther back, so a positive bias puts the unit behind more of the scene.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md), [Tile_NearCornerPoint](Tile_NearCornerPoint.md), [Tile_NearSidePoint](Tile_NearSidePoint.md)
- Reads: [EventDepthSortRecord](../structs/EventDepthSortRecord.md), [SceneSlotDrawBlock.depth_boxes](../structs/SceneSlotDrawBlock.md#depth_boxes)

## Referenced by

- Observed behaviours: [CharShapeDepthSortOffset](../behaviors/CharShapeDepthSortOffset.md), [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md), [ResultLabelsRunOnlyInsideTheDrawDepthRange](../behaviors/ResultLabelsRunOnlyInsideTheDrawDepthRange.md), [WhatIsDrawnInFrontInABattle](../behaviors/WhatIsDrawnInFrontInABattle.md)

## Notes

Name is ours.

## Open questions

? what scene object flag +0x15C bit 4 marks.
