# TileOverlay_TileHasMark

- **Address:** `0x1400D9CF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int TileOverlay_TileHasMark(int kind, int tile)`
- **Callers:** sub_140255AB0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a tile carries a mark of a given kind.

## Behavior

- V: kinds 0, 2..4, 6, 8..12 and 14: bit 'kind' of the tile's record; kind 1: byte_140D8DCB6[8 x tile] & 2.
- V: kind 13: 0 when the state bit (+6192) is set; else 1 when the tile's unit (kind-1 entry) or the tile itself (kind-2 entry) is in the 10-entry list at qword_143CDA080 (24-byte entries from +8).

## State touched

- Reads: [g_TileMarkObject](../globals/g_TileMarkObject.md)

## Referenced by

- Called by: [TileMarks_ToOverlayIds](TileMarks_ToOverlayIds.md)
- Observed behaviours: [TileMarkObjectLayout](../behaviors/TileMarkObjectLayout.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
