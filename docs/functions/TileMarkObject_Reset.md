# TileMarkObject_Reset

- **Address:** `0x1401EBB48`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char TileMarkObject_Reset(void *marks)`
- **Callers:** Battle_Init, Deployment_ResetState, Deployment_Start, sub_1400E1D30, sub_1401F3EF4
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the tile mark object (g_TileMarkObject, class EnhancedMarkingUtility, 0x300 bytes) back to its start: no marked places, every tile's flag at its own number.

## Behavior

- V: 10 records of 24 bytes from +8: dword +8 = 0 and the four dwords after it = -1.
- V: the 512 flag bytes from +0xF8 (one a tile, by tile number): the low 6 bits become the tile number & 0x3F, bit 7 is kept.
- V: byte +0x2F8 (after the flags) = 0; TileOverlay_Update reads it as 'the marks changed', sub_140208D68 and sub_140210AF0 set it.

## Referenced by

- Observed behaviours: [TileMarkObjectLayout](../behaviors/TileMarkObjectLayout.md)

## Open questions

None recorded.
