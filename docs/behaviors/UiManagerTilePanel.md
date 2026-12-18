# UiManagerTilePanel

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [g_GameUIManager](../globals/g_GameUIManager.md), [GameUIManager_Construct](../functions/GameUIManager_Construct.md), [GameUIManager_Destroy](../functions/GameUIManager_Destroy.md), [TileOverlay_Update](../functions/TileOverlay_Update.md), [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [TileOverlay_SetMarkBit](../functions/TileOverlay_SetMarkBit.md), [TileOverlay_TileHasMark](../functions/TileOverlay_TileHasMark.md), [TileOverlay_ClearAll](../functions/TileOverlay_ClearAll.md), [TileOverlay_ClearKind](../functions/TileOverlay_ClearKind.md), [TileOverlay_MarkFlaggedTiles](../functions/TileOverlay_MarkFlaggedTiles.md), [TileMarks_ToOverlayIds](../functions/TileMarks_ToOverlayIds.md), [TileOverlay_RefreshMarks](../functions/TileOverlay_RefreshMarks.md), [CursorTile_ProjectToScreen](../functions/CursorTile_ProjectToScreen.md), [Unit_MouseHitTest](../functions/Unit_MouseHitTest.md), [Battle_MoveRange_Commit](../functions/Battle_MoveRange_Commit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tile overlay (the blue and yellow squares, the cursor's mark) is the BattleMapPanelController inside the UI manager at +0x170: 0x18 bytes of head, one 12-byte entry a tile for 512 tiles, then its own fields up to +0x1848.

## Behavior

- V: the panel's entry of tile n is at panel + 0x18 + 12 n: dword +0 the mark bits (one a kind: 0 the cursor, 1 and 2 the move range, 9 and 10 areas, 13 a hidden place, 14 the unit under the mouse), word +4 and float +8 written by TileOverlay_Rebuild (the float read as an integer by CursorTile_ProjectToScreen, sub_140264150 and Unit_MouseHitTest through manager + 0x190 + 12 n).
- V: after the entries (panel offsets): +0x1818 the kind of range Battle_MoveRange_Build marks (15 at rest), +0x181C the cursor's tile (-1 none), +0x1820 the battle state seen last, +0x1824 a mouse flag seen last, +0x1828 the unit under the mouse, +0x182C 'changed' (read by TileOverlay_RefreshMarks as manager + 0x199C), +0x182D, +0x1830 two qwords: the battle states (one bit each) whose start redraws the overlay.
- V: the panel is reached as manager + 0x170 at 15 call sites (add / lea), and directly as manager + 0x190 (the entries' floats), + 0x1988 (the range kind: Battle_MoveRange_Commit, sub_14027DDB8) and + 0x199C (TileOverlay_RefreshMarks).
- V: GameUIManager is 0x1E70 bytes: allocated, zeroed and freed with that size in GameTelemetryManager_Construct, sub_1400B39E8, sub_1400B4C50 and its singleton's destructor; nothing copies it whole.

## Open questions

? what the word at entry +4 holds (TileOverlay_Rebuild keeps the smaller of two values there).
