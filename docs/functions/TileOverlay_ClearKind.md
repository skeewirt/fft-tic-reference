# TileOverlay_ClearKind

- **Address:** `0x1400D9E80`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TileOverlay_ClearKind(void *overlay, int kind)`
- **Callers:** TileOverlay_Update
- **Callees:** TileOverlay_SetMarkBit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears one kind of mark (one bit) on every tile of the tile overlay.

## Behavior

- V: TileOverlay_SetMarkBit(overlay, kind, 0, tile) for tiles 0 to 0x1FF.
- V: TileOverlay_Update clears kinds 2, 3, 4, 6, 7, 8, 9 and 10 this way when the battle state changes.

## State touched

- Calls: [TileOverlay_SetMarkBit](TileOverlay_SetMarkBit.md)

## Referenced by

- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
