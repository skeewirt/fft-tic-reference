# TileMarkObjectLayout

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [g_TileMarkObject](../globals/g_TileMarkObject.md), [TileMarkObject_Reset](../functions/TileMarkObject_Reset.md), [TileOverlay_Update](../functions/TileOverlay_Update.md), [TileOverlay_TileHasMark](../functions/TileOverlay_TileHasMark.md), [Battle_SaveCapture](../functions/Battle_SaveCapture.md), [Battle_RestoreCapture](../functions/Battle_RestoreCapture.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tile mark object (g_TileMarkObject, EnhancedMarkingUtility) is 0x300 bytes: ten 24-byte place records from +8, one flag byte a tile for 512 tiles from +0xF8, and a 'changed' byte at +0x2F8.

## Behavior

- V: sub_1400E1D30 allocates it with 0x300 bytes (alignment 0x40); sub_1401EB958 and sub_1401FA044 free it with that size.
- V: the flag of tile n is byte +0xF8 + n: low 6 bits its number & 0x3F at reset, bit 6 set by sub_140208D68, bit 7 kept across a reset.
- V: Battle_SaveCapture copies the 512 flags out through the stack and Battle_RestoreCapture back (0x200 bytes each way).

## Open questions

None recorded.
