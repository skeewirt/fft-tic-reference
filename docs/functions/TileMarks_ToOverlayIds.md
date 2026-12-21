# TileMarks_ToOverlayIds

- **Address:** `0x140255AB0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TileMarks_ToOverlayIds(...)`
- **Callers:** TileOverlay_RefreshMarks
- **Callees:** TileOverlay_TileHasMark, sub_1402557F0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Maps the mark bits of one tile to the overlay looks drawn on it, in three groups: cursor, range, and kind 13.

## Behavior

- V: the mark word holds one bit per kind (bit = 1 << kind). Cursor group: kind 9 gives overlay 3, kind 10 overlay 4, otherwise kind 0 gives 1 (2 with kind 1); kind 14 adds overlay 18 (19 with kind 1).
- V: range group, tested in order so a later kind replaces an earlier one: kind 2 gives 5, 3 gives 6, 4 gives 7, 11 gives 14, 12 gives 15; kinds 6, 7, 8 give 8, 9, 10 alone and the mixed 11, 12, 13 over an earlier range kind. Kind 9 or 10 together with kind 0 makes the range look 16.
- V: kind 13 adds overlay 17 on its own; kinds 5 and 15 are not tested.
- V: each look found clears bit 0 of the second argument's word and is stored through sub_1402557F0; the result's bit 0 is set when no look was stored.
- V: seen live, one kind at a time on a cross of tiles: 0 white outline, 2 blue, 3 red, 4 yellow, 6 / 7 / 8 small blue / red / yellow, 9 yellow-green outline, 10 orange, 11 bright blue, 12 green, 14 faint white; 1, 5, 13 and 15 drew nothing alone. Kind 3 set on tiles of the move range replaced their blue with red. See the behavior BattleTileMarkLooks.

## State touched

- Calls: [TileOverlay_TileHasMark](TileOverlay_TileHasMark.md)

## Referenced by

- Called by: [TileOverlay_RefreshMarks](TileOverlay_RefreshMarks.md)
- Observed behaviours: [BattleTileMarkLooks](../behaviors/BattleTileMarkLooks.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
