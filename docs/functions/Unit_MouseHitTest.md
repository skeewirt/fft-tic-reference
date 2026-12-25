# Unit_MouseHitTest

- **Address:** `0x1401F6E7C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Unit_MouseHitTest(void *scene, ...)`
- **Callers:** sub_14024A6E8
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401F8618, sub_14027A46C, sub_1400D425C, cosf, sinf

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tests the mouse position against the hit areas of the units on the field.

## Behavior

- V: loads the CharShape row's char_mouse_collision key (dword at +0x28) and looks up CharMouseCollision (table 334); the collision row's float +8 (times 0.5) and +0xC / +0x10 size the area tested around the unit's tile.
- V: it takes a group and its face ranges ({group, view mask, first triangle, triangles, first quad, quads}); SceneColourPair_WriteVertexColours calls it once, with group 0, before it places groups 1 to 8 for the frame.
- V: it starts its list over on every call (count +128 = 0) and adds the units' areas after the faces, only for units on a tile whose square it found; the list holds 0x2000 records of 84 bytes (byte +82: 1 a unit's area, 0 a face's triangle), two a quad.
- V: the CharMouseCollision floats are read at 0x1401F7942 (+8, column width: multiplied by 0.5 and by the cosine and sine of the tile angle for the quad's half-extents), 0x1401F79D4 (+0xC, column top) and 0x1401F7A68 (+0x10, column bottom); the last two are subtracted from the unit's screen y for the quad's vertical edges. +0 and +4 are never read.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md), [MouseHitTestHasRoomForSeventeenDrawnUnits](../behaviors/MouseHitTestHasRoomForSeventeenDrawnUnits.md), [TileListsOnTheStack](../behaviors/TileListsOnTheStack.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Notes

Name is ours; only the collision lookup was read closely.

## Open questions

None recorded.
