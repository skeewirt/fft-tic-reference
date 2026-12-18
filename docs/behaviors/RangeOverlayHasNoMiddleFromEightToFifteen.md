# RangeOverlayHasNoMiddleFromEightToFifteen

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [RangeOverlay_BuildRowMasks](../functions/RangeOverlay_BuildRowMasks.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The AI's range overlay for a range of 8 to 15 is a ring: the rows near its centre are empty, because the table of row masks holds only half-widths 0 to 7.

## Behavior

- V: tbl_RangeRowMasks holds 0x0100, 0x0380, 0x07C0, 0x0FE0, 0x1FF0, 0x3FF8, 0x7FFC, 0xFFFE (half-widths 0 to 7 around column 7), then 0. Row k from the centre takes entry range - k: entries 8 to 15 give no tiles.
- V: a range of 16 or more marks every tile of both levels instead.

## Open questions

? Whether any action of the game reaches 8 to 15 here (the range plus the area in mode 2 can).
