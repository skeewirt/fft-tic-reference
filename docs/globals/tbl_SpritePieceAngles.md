# tbl_SpritePieceAngles

- **Kind:** global
- **Address:** `0x140673850`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

int16[32], 26 used: the angle of a sprite frame by the angle index in its record (byte 0 >> 3), in 1/4096 of a turn about the unit's ground point: 0, 182, 262, 301, 304, 307, 341, 489, 512, 626, 683, 797, 1024, 1365, 1366, 1422, 1456, 1479, 1536, 1593, 1650, 1707, 1741, 1763, 1821, 1877 (SceneUnit_DrawFrame, EquipSprite_BuildPieces)

## Referenced by

- Observed behaviours: [AFrameAngleTurnsTheWholeBody](../behaviors/AFrameAngleTurnsTheWholeBody.md), [ASpriteFrameIsPiecesOfOneSheetPage](../behaviors/ASpriteFrameIsPiecesOfOneSheetPage.md), [EffectLayersPlayTheEffectFileSequences](../behaviors/EffectLayersPlayTheEffectFileSequences.md)

## Open questions

None recorded.
