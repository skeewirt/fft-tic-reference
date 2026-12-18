# TileOverlay_SetMarkBit

- **Address:** `0x1400D9C44`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TileOverlay_SetMarkBit(void *overlay, int bit, char on, unsigned tile)`
- **Callers:** TileOverlay_Update, sub_1400D9CA8, sub_1400D9E80, sub_1401EF0D8
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets or clears one bit of a tile's mark in the tile overlay, and notes whether anything changed.

## Behavior

- V: a tile's mark is three dwords at overlay + 4 x 3 x (tile + 2) (96 bits); `bit` picks the dword (bit >> 5) and the bit in it.
- V: tiles from 0x200 on are ignored.
- V: byte +6188 of the overlay is or-ed with 1 when the bit changes (on and it was clear, or off and it was set).

## Referenced by

- Observed behaviours: [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)

## Open questions

None recorded.
