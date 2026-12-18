# TileListsOnTheStack

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [Unit_MouseHitTest](../functions/Unit_MouseHitTest.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Four functions keep a list with one entry a tile (512) in their own stack frame: sub_14027DDB8 and sub_14027E5D4 a byte, TileOverlay_Rebuild a float, Unit_MouseHitTest 16 bytes.

## Behavior

- V: sub_14027DDB8 and sub_14027E5D4: byte [rsp + 0x20 + tile], a copy of bit 0 of each tile's move flag taken before it is cleared, read back while the way is traced (two instructions each).
- V: TileOverlay_Rebuild: float [rsp + 0x70 + 4 tile], filled through sub_1400DBA8C from its begin and end pointers, then read and written per face (four instructions).
- V: Unit_MouseHitTest: 16 bytes a tile at [rbp + 0xB0 + 16 tile] (float, dword, float, flag byte), cleared by a walk of 0x200 entries from rbp + 0xB8, read and written through rdx / r14 / rsi x 8 with the index doubled (16 instructions).
- V: none of the four calls itself; all run on the game's thread.

## Open questions

None recorded.
