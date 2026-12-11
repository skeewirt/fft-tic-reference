# MapUITextures_GetFrameTexture

- **Address:** `0x1400D578C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void *MapUITextures_GetFrameTexture(void *manager, int slot, int frame)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the texture handle of a UI texture slot's frame from the 40-byte per-slot records.

## Behavior

- V: returns the handle of record (2 * slot + frame); when both sheet counts of the slot (manager +1840 / +1860, column and row counts) are non-zero it uses frame 0 whatever frame is asked; otherwise the frame index comes from the slot's animated timer.
- V: with the two grid bytes of the slot (manager +slot+1840 and +slot+1860: RefinedBgUITexture columns sheet_column_count and sheet_row_count) both non-zero it returns frame 0 (0x1400D57DD); otherwise the frame index comes from the animated float timer of the slot at manager +4 x slot +1600 (0x1400D57E1).
- V: the slot is checked against 0x14 first; the manager is the object at g_CharaRenderer +148104.

## Referenced by

- Observed behaviours: [MapUiTextureSheetsAreCutByTheFirstSlotsGrid](../behaviors/MapUiTextureSheetsAreCutByTheFirstSlotsGrid.md)

## Open questions

None recorded.
