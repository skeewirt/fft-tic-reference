# SceneWindow_ScaleCornerColours

- **Address:** `0x1402CA0E0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneWindow_ScaleCornerColours(uint8_t *row, int scale, uint8_t *prim)`
- **Callers:** BattleStart_ObjectiveTask (four sites), sub_1402CB054 (six sites)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the four RGB corner colours of a battle scene window colour row into the four vertices of a gouraud primitive, each channel times scale / 128.

## Behavior

- V: prim[12..14] = row[4..6] x scale / 128, prim[24..26] = row[8..10] x scale / 128, prim[36..38] = row[12..14] x scale / 128, prim[48..50] = row[16..18] x scale / 128 (integer division).
- V: it reads no other byte of the row: the dword at +0 and the bytes +7, +11, +15 and +19 are never read here.
- V: BattleStart_ObjectiveTask (four call sites) passes 128 as the scale, so the bytes are copied unchanged there; sub_1402CB054 (six call sites) passes a register as the scale and its row pointer comes from its own argument, which was not followed.

## State touched

- Reads: [SceneWindowColourRow](../structs/SceneWindowColourRow.md)

## Referenced by

- Observed behaviours: [SceneWindowColourRowsOnlyCornerBytesRead](../behaviors/SceneWindowColourRowsOnlyCornerBytesRead.md)

## Notes

The objective task builds the row pointer as the table of scene window colours + 20 x row and passes it here only; no other reader of that table exists. The primitive is one of the 184-byte records of the draw list.

## Open questions

? which rows sub_1402CB054 passes and with what scale.
