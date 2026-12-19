# BattleTileRecord

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One tile of the battle map in g_BattleTileTable: 256 records per layer, two layers (layer 1 at +0x800), index x + y * width. The same 8 bytes stand in the map's resource file (format MapResourceFile); BattleMap_LoadTiles copies them.

## Fields

| Offset | Field | Type | Conf | Meaning | Read by | Written by |
|---|---|---|---|---|---|---|
| <a id="surface"></a>`0x0` | surface | `uint8` | V | Low 6 bits: the surface, the row of the Land table. 0x3F: BattleRange_FlagTargetTiles never flags the tile. Bit 0x40: what stands on the tile, and the cursor, is sorted from 5 units inside the tile's near corner, not 1, so as a little further from the camera (Tile_NearCornerPoint; 2,850 tiles on 110 maps have it). Bit 0x80 is not copied by BattleMap_LoadTiles. | [Battle_MoveRange_CheckStep](../functions/Battle_MoveRange_CheckStep.md), [BattleRange_FlagTargetTiles](../functions/BattleRange_FlagTargetTiles.md) |  |
| <a id="height"></a>`0x2` | height | `uint8` | V | Counted twice in the half-step heights of the reach rules The height in whole steps (12 units of the mesh each), as the battle screen shows it. On a water tile it is the bottom. | [Battle_MoveRange_CheckSource](../functions/Battle_MoveRange_CheckSource.md), [BattleRange_MarkArcReach](../functions/BattleRange_MarkArcReach.md), [BattleRange_MarkTileInBand](../functions/BattleRange_MarkTileInBand.md), [Unit_GetReachHeight](../functions/Unit_GetReachHeight.md) |  |
| <a id="slope_depth"></a>`0x3` | slope_depth | `uint8` | V | Bits 0..4 add to the half-step height; bits 5..7 times 2 add to a target's height and only conditionally to the attacker's (Unit_GetReachHeight). Bits 0..4: how many steps the raised corners are above the height. Bits 5..7: the water's depth in steps; the water is drawn that many steps above the height (all 555 water tiles of the stock models' first grids). | [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md), [BattleRange_MarkArcReach](../functions/BattleRange_MarkArcReach.md), [BattleRange_MarkTileInBand](../functions/BattleRange_MarkTileInBand.md), [Unit_GetReachHeight](../functions/Unit_GetReachHeight.md) |  |
| <a id="corners"></a>`0x4` | corners | `uint8` | V | Four 2-bit fields, one per edge (shift 0 = the +x edge, 2 = -x, 4 = -y, 6 = +y): the edge's height is 2 * height + slope * field in half-steps (the move-range builder). The field is the number of raised corners on that edge, 0 to 2. (corners & 5) equal to 1 or 4 marks a one-axis slope for Battle_MoveRange_InitTiles. | [Battle_MoveRange_CeilingAbove](../functions/Battle_MoveRange_CeilingAbove.md), [Battle_MoveRange_CheckSource](../functions/Battle_MoveRange_CheckSource.md), [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md) |  |
| <a id="flags5"></a>`0x5` | flags5 | `uint8` | V | Bit 0x40 set by BattleRange_FlagTargetTiles on the targetable tiles (I: the yellow mark). Bit 0x20 = a lit Move tile, written by Battle_MoveRange_Commit (live, 2026-11-05 and the 2026-11-09 captures). Low 5 bits: the tile's thickness in height steps; its underside is 2 * (height - thickness) half-steps (Battle_MoveRange_CeilingAbove). A projectile stops inside it; 0 = solid down to height 0 (ProjectilePath_HitTest). Bits 0x20 and 0x40 are set on about 2,900 tiles of the stock files; a deployment clears both on every tile when it starts and when it ends. | [Battle_MoveRange_CeilingAbove](../functions/Battle_MoveRange_CeilingAbove.md) | [Battle_MoveRange_Commit](../functions/Battle_MoveRange_Commit.md), [BattleRange_FlagTargetTiles](../functions/BattleRange_FlagTargetTiles.md) |
| <a id="flags6"></a>`0x6` | flags6 | `uint8` | V | Bit 0x01: BattleRange_FlagTargetTiles skips the tile; bit 0x02: BattleRange_MarkWeaponReach clears its weapon mark. Bit 0 = the cursor cannot go there; bit 1 = no unit can stand there; bits 2..3 = how dark a unit's colours are on it (I); bits 4..6 = a number ProjectilePath_HitTest notes when a shot hits the tile, which nothing uses; bit 7 = units may cross it but not stop. | [Battle_MoveRange_InitTiles](../functions/Battle_MoveRange_InitTiles.md), [BattleRange_FlagTargetTiles](../functions/BattleRange_FlagTargetTiles.md), [BattleRange_MarkWeaponReach](../functions/BattleRange_MarkWeaponReach.md) |  |
| <a id="hidden_from"></a>`0x7` | hidden_from | `uint8` | V | From which camera corners the tile cannot be seen: the low half for a low camera, the high half for a high one (BattleCamera_TurnForTile). |  |  |

## Behavior

- V (data): where a map has nothing on the upper level the stock record is 0 but for byte 6, which is 1: closed to the cursor.
- V (seen live 2026-12-19, map 85): with the upper level's records written all 0 (byte 6 too), Battlefield View offers 'Height Toggle' on the ground tiles, which it does not with the stock records: an all-zero upper record reads as a tile at height 0.
- V: the reach code reads it through g_BattleTileTable + 8 * (x + y * width + 256 * layer), width and height from g_BattleMapSize.

## Referenced by

- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md), [MoveRangeRules](../behaviors/MoveRangeRules.md)

## Notes

Detail and evidence: the function sheets linked from this page.

## Open questions

? byte +1: copied, 0 in every stock grid.
