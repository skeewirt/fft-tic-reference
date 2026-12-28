# SceneUnit_BuildShadowQuad

- **Address:** `0x140261FCC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `char SceneUnit_BuildShadowQuad(__int64 unit, __int64 *size)`
- **Callers:** sub_140262D90
- **Callees:** SceneUnit_GetDrawPoint, BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the four points of a scene unit's ground shadow.

## Behavior

- V: the quad is written to scene unit +0x31C..+0x339, four points of x, y, z.
- V: the two size dwords are multiplied by the float at unit +0x3C0 when it is above 0.
- V: the height is -12 x the tile's height (the draw point's y when byte unit +792 is 2); the corners follow the tile's slope type (tile record byte +4) and slope height (byte +3 & 0x1F).

## State touched

- Calls: [SceneUnit_GetDrawPoint](SceneUnit_GetDrawPoint.md), [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Notes

Was sub_140261FCC.

## Open questions

? who writes the float at +0x3C0.
