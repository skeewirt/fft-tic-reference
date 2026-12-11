# SpriteEffectKindFlags

- **Kind:** table
- **Area:** [Graphics](../areas/graphics.md)
- **Storage:** Executable
- **Address:** `0x140702BE8`
- **Rows:** 32 rows of 1 byte
- **Keyed by:** kind 0..31
- **Row layout:** [SpriteKindFlagRow](../structs/SpriteKindFlagRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One flag byte per sprite record kind: a recolour switch compared with the draw call's colour argument. Verdict: engine-data.

## Behavior

- V: the byte at index (record word +4) & 0x1F is compared (inequality) with the draw call's colour argument, for the kinds 8, 9 and 30 or when dword_142E8017C is set; a difference recolours the piece
- V: the one reader reaches the table through an image-relative displacement

## Referenced by

- Observed behaviours: [ExeTablesReadThroughImageRelativeDisplacements](../behaviors/ExeTablesReadThroughImageRelativeDisplacements.md)

## Notes

Our names. Tags: V layout, I meaning.

## Open questions

- ?: what kinds 4, 5, 20..28 are
