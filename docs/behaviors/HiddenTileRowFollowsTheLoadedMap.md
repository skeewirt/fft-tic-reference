# HiddenTileRowFollowsTheLoadedMap

- **Kind:** observed behaviour
- **Scope:** engine (hidden items and traps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Map_LoadBattleData](../functions/Map_LoadBattleData.md), [MoveFind_ProbeTile](../functions/MoveFind_ProbeTile.md), [Battle_SaveCapture](../functions/Battle_SaveCapture.md), [Battle_RestoreCapture](../functions/Battle_RestoreCapture.md), [g_MoveFindWorkingRow](../globals/g_MoveFindWorkingRow.md), [g_LoadedMapId](../globals/g_LoadedMapId.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The hidden tiles of a battle (Move-Find items and traps) are the 24 bytes Map_LoadBattleData copies from the map's row of tbl_MapMoveFind into g_MoveFindWorkingRow; that copy rides the battle's capture, and MoveFind_ProbeTile is the only code that reads it.

## Behavior

- V: Map_LoadBattleData(map) copies row map x 24 of tbl_MapMoveFind (movups 16 bytes, movsd 8) into g_MoveFindWorkingRow before it looks for the map's block, and stores the same id in g_LoadedMapId once the block is found.
- V: the 24 bytes of g_MoveFindWorkingRow are touched by four functions only: Map_LoadBattleData writes them, MoveFind_ProbeTile reads them, Battle_SaveCapture copies them into the capture and Battle_RestoreCapture copies them back. A battle resumed from a mid-battle save or retried uses the row saved with it, not the table's row of that moment.
- V: a hidden tile's place is byte +0 of its 6 bytes: x in the high 4 bits, y in the low 4 bits, so a hidden tile can only be at x and y 0..15; MoveFind_ProbeTile compares them with the probed tile's x and y bytes.
- V: MoveFind_ProbeTile keys the taken bits by scene variable 51 (four bits a map, two maps a byte, bit 0x80 >> (tile + 4 x (map & 1)) of byte map / 2), not by g_LoadedMapId.
- V (seen live 2026-12-18, Mandalia Plain, map 85): stepping on its hidden tile 1 at (4, 4) with the find bit set gave 'Obtained a high potion!' (the rare item) and set bit 0x04 of byte 42 of the taken bits.

## Open questions

None recorded.
