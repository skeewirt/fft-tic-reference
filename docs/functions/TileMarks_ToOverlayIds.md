# TileMarks_ToOverlayIds

- **Address:** `0x140255AB0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TileMarks_ToOverlayIds(...)`
- **Callers:** not recorded
- **Callees:** TileOverlay_TileHasMark

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Maps the marks of a tile to overlay ids 1..17 (kind 13 gives 17).

## Behavior

- V: asks TileOverlay_TileHasMark per kind and maps the marks to overlay ids 1..17; the mark kind 13 maps to overlay 17.

## State touched

- Calls: [TileOverlay_TileHasMark](TileOverlay_TileHasMark.md)

## Referenced by

- Called by: [TileOverlay_RefreshMarks](TileOverlay_RefreshMarks.md)
- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
