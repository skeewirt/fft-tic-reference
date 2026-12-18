# TileOverlay_MarkFlaggedTiles

- **Address:** `0x1400D9CA8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TileOverlay_MarkFlaggedTiles(void *overlay)`
- **Callers:** Battle_TimelineFocusCamera, TileOverlay_Update, sub_1401FAA24, sub_1402039C4, sub_140206F90
- **Callees:** TileOverlay_SetMarkBit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the tile overlay's kind 10 mark to exactly the tiles whose record has bit 7 of byte 5 (the tiles an action's area covers).

## Behavior

- V: for tiles 0 to 0x1FF, TileOverlay_SetMarkBit(overlay, 10, record byte 5 >> 7, tile), reading the records of g_BattleTileTable in order.

## State touched

- Calls: [TileOverlay_SetMarkBit](TileOverlay_SetMarkBit.md)

## Referenced by

- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
