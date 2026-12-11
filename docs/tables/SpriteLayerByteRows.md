# SpriteLayerByteRows

- **Kind:** table
- **Area:** [Graphics](../areas/graphics.md)
- **Storage:** Executable
- **Address:** `0x1406738F0`
- **Rows:** 3 rows of 24 bytes (80 to the next symbol)
- **Keyed by:** row 0..2, overhead status icon index 0..19 (the columns 20..23 are never reached)
- **Row layout:** [SpriteLayerByteRow](../structs/SpriteLayerByteRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Three rows of bytes stored into the piece-list object of a unit's overhead status icon (+18 / +19), indexed by the icon index (row 0 by a projectile kind). Verdict: designer-data.

## Behavior

- V: the set-up copies row b to +18 and row c (or row a, for the first branch) to +19
- V: the index is the status icon byte of the scene unit (0..21), not a sprite kind; the reader splits the indexes 20 and 21 off before it indexes the rows, so columns 20..23 are never read
- V: the only reader reaches the rows through an image-relative displacement

## Referenced by

- Observed behaviours: [ExeTablesReadThroughImageRelativeDisplacements](../behaviors/ExeTablesReadThroughImageRelativeDisplacements.md)

## Notes

Our names. Tags: V layout, I meaning.

## Open questions

- ?: what the bytes at +18 and +19 control
