# SceneUnit_FrameRecord

- **Address:** `0x14026AC58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void **SceneUnit_FrameRecord(void *scene, void *layer, uint16_t frame, uint16_t sequence, void **table, void **record)`
- **Callers:** SceneUnit_DrawFrame
- **Callees:** BattleMap_GetTileRecord, sub_140283AB8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the record of one frame of a battle unit's sprite: the plain one, or its variant for a unit standing in water.

## Behavior

- V: for a frame below 0xD2 the table is the layer's frame table (layer +0x20): a count, 208 record pointers (frame f at entry f + 1) and 208 more for the same frames in water (entry f + 209). Frames 0xD0 and 0xD1 have no record (a frame of 0xD0 or more, below the 0xD2 of the other tables).
- V: it reads the tile under the unit (BattleMap_GetTileRecord at the unit's position words +76 / +80 and layer byte +138): a tile with no depth (its byte 3 below 0x20) gives the plain record.
- V: a unit of mode 1 (+300 & 3) takes the water variant unless its flags (+352) have a bit of 0x240.
- V: on a tile with depth the water variant is taken when the unit's height word (+78) puts it in the water: 12 x (the tile's height + its depth) is compared with 12 - height and 36 - height; from the second up it takes entry 209 for every frame.
- V: the plain record is kept for a unit whose status flags (+352) have 0x20, whose status object reports bits 0x60 (sub_140283AB8), and for sprite ids 0x9B and 0x9E.
- V: frames 0xD2 and up come from two other tables (unk_140CE3880, or unk_140CEB568 for a sequence of 600 or more), entry frame - 209 with depth and frame - 1 without.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Called by: [SceneUnit_DrawFrame](SceneUnit_DrawFrame.md)
- Observed behaviours: [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md)

## Notes

Read whole in IDA (2026-12-02); was sub_14026AC58. I: the variants are the same poses cut off at the water line.

## Open questions

? what the two tables for frames 0xD2 and up hold.
