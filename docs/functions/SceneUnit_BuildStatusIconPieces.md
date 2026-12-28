# SceneUnit_BuildStatusIconPieces

- **Address:** `0x1402664C8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 SceneUnit_BuildStatusIconPieces(uint8_t *sceneUnit)`
- **Callers:** SceneObjects_DrawAll
- **Callees:** SceneUnit_DrawList, sub_1400D3150, Tile_NearCornerPoint, sub_140261F60, sub_140274D20

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the piece-list object of a scene unit's overhead status icon (the two layer bytes and the draw arguments) and submits it to SceneUnit_DrawList.

## Behavior

- V: the icon index is the byte at scene unit +881 (0..21, kept by SceneUnit_CycleStatusIcon, which clamps it to 0x15); the piece-list object is the pointer at unit +888.
- V: index 21 writes the word 0xB072 into piece-list +18 / +19 (and, when the blink word at unit +886 is non-zero, +19 = 0xBC); index 20 takes a 2-bit projectile kind from byte +117 of the record at unit +328.
- V: for the other indexes below 20 byte +18 comes from row 1 of SpriteLayerByteRows (+24) and byte +19 from row 2 (+48), both indexed by the icon index; for the icons 9 and 10 with the blink word non-zero byte +19 is that value plus 12.
- V: index 0 (no icon) and a record byte +7 that is not 0xFF: byte +18 comes from the projectile kind table (row at +32 of tbl_ProjectileEffectKinds) and byte +19 from row 0 of SpriteLayerByteRows, indexed by that record byte; with +7 equal to 0xFF it uses rows 1 and 2 at index 0.
- V: the reader indexes the table with a byte clamped to 0..0x15 and splits the indexes 0x14 and 0x15 off before indexing, so columns 20..23 of every row are never reached.
- V: it then builds the icon's screen position from unit words +76 / +78 / +80, +100 / +102 / +108..+112 and the signed bytes +882 / +883, steps one pixel up when unit byte +884 has bit 4 set, and (when qword_143CD9DA8 is 0) calls SceneUnit_DrawList with the object's count byte +3.
- V (2026-12-27): the bytes +0x372 and +0x373 of the scene unit are the icon's signed x and y offsets (added at 0x14026661B and 0x1402665F4).

## State touched

- Calls: [SceneUnit_DrawList](SceneUnit_DrawList.md), [Tile_NearCornerPoint](Tile_NearCornerPoint.md)
- Writes: [SceneUnitPieceList.layer_byte_a](../structs/SceneUnitPieceList.md#layer_byte_a), [SceneUnitPieceList.layer_byte_b](../structs/SceneUnitPieceList.md#layer_byte_b)

## Referenced by

- Observed behaviours: [ExeTablesReadThroughImageRelativeDisplacements](../behaviors/ExeTablesReadThroughImageRelativeDisplacements.md)

## Notes

The three row bases of SpriteLayerByteRows are read through an image-relative displacement (no database cross-reference). Stock row 1 climbs in steps of 14 from 0, row 2 and row 0 hold values 176..200; what the two bytes select inside the draw list is not decoded.

## Open questions

? what piece-list bytes +18 / +19 select in SceneUnit_DrawList (a sheet row or a piece priority).
