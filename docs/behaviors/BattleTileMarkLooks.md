# BattleTileMarkLooks

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TileMarks_ToOverlayIds](../functions/TileMarks_ToOverlayIds.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a tile's mark bits become the coloured panels drawn on the battlefield. Each tile has a mark word in the tile panel (one bit per mark kind, set by `TileOverlay_SetMarkBit`). When the panel's changed flag is set, `TileOverlay_RefreshMarks` asks `TileMarks_ToOverlayIds` for every tile, which turns the bits into overlay looks in three groups: the cursor group (kinds 0, 1, 9, 10, 14), the range group (kinds 2 to 12) and kind 13 on its own. A tile can show one look of each group at once. Inside the range group a later kind replaces an earlier one, except that the small kinds 6, 7 and 8 drawn over another range kind give a mixed look (a coloured tile with a small inner square).

## Behavior

- V: kind 0: A white outline (the cursor's own tile). With kind 1 too, the second cursor look.
- V: kind 1: Draws nothing alone (seen live); it only changes the look of kind 0.
- V: kind 2: Blue: the move range (overlay 5).
- V: kind 3: Red (overlay 6). Seen live: set on tiles that also carry kind 2 it replaces their blue.
- V: kind 4: Yellow (overlay 7): the target range.
- V: kind 5: Draws nothing (seen live); the function does not test it.
- V: kind 6: A small blue square (overlay 8); over an earlier range kind, the mixed overlay 11.
- V: kind 7: A small red square (overlay 9); over an earlier range kind, the mixed overlay 12.
- V: kind 8: A small yellow square (overlay 10); over an earlier range kind, the mixed overlay 13.
- V: kind 9: A yellow-green outline (overlay 3, cursor group); with kind 0 on the same tile the range group shows overlay 16 instead of its own look.
- V: kind 10: Orange (overlay 4, cursor group): the area an action will hit; like kind 9, with kind 0 on the same tile the range group shows overlay 16.
- V: kind 11: Bright blue (overlay 14), replacing the earlier range kinds.
- V: kind 12: Green (overlay 15), replacing the earlier range kinds.
- V: kind 13: Overlay 17, kept apart from the other groups; drew nothing alone on the field (seen live).
- V: kind 14: A faint white panel (overlay 18, or 19 with kind 1).
- V: kind 15: Draws nothing (seen live); the function does not test it.

## Open questions

None recorded.
