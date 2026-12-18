# BattleCaptureKeepsTheFirst512Tiles

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_SaveCapture](../functions/Battle_SaveCapture.md), [Battle_RestoreCapture](../functions/Battle_RestoreCapture.md), [g_BattleTileTable](../globals/g_BattleTileTable.md), [g_TileMarkObject](../globals/g_TileMarkObject.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle's capture (a mid-battle autosave, a Retry) keeps 0x1000 bytes of the tile table (the 512 records of both levels) and the mark object's 512 flags, and nothing else of the map's tiles.

## Behavior

- V: Battle_SaveCapture memmoves 0x1000 bytes from g_BattleTileTable into the capture block (unk_14089AC50); Battle_RestoreCapture memmoves them back.
- V: the mark flags go through a 0x200-byte stack buffer each way (Mem_CopyChecked from +0xF8 of the mark object).
- V (seen live 2026-12-18): byte 5 of the records comes back as it was when the capture was made (bit 0x20, the lit move tiles of that moment, included).

## Open questions

None recorded.
