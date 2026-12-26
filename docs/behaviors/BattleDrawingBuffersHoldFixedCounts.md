# BattleDrawingBuffersHoldFixedCounts

- **Kind:** observed behaviour
- **Scope:** engine (battle drawing, Enhanced)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [DrawList_Submit](../functions/DrawList_Submit.md), [HdSheetGroup_ClaimClutEntry](../functions/HdSheetGroup_ClaimClutEntry.md), [HdLayer_BuildTextures](../functions/HdLayer_BuildTextures.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What a frame of a battle can draw is bounded by several buffers of fixed size, shared by units, cursor and effects; the count of units that fits depends on the pieces each unit is drawn from. Two of the writers do not test for a full buffer.

## Behavior

- V: sprite quads are taken from a ring of 2,560 entries of 136 bytes with a 16-bit index and no test for an entry still in use.
- V: the HD draw list has room for 3,072 records of 152 bytes (the count is the constant at 0x1401E7106); its writers do not test the count.
- V: the HD vertex upload buffer has room for 12,288 vertices (0x1403CD9C1); the copy in DrawList_Submit has no size test.
- V: the renderer's texture table has 2,047 handles; when it is full the handle is 0. I: the piece is then drawn without a picture.
- V: one sheet group holds 16 palettes, and per frame 128 piece rectangles and 128 textures (palette x rectangle).
- V: two extra attack pages exist; a unit that finds neither free keeps the pieces it had (no crash).
- I: a unit of P pieces takes about 2P + 1 quads and 4P + 3 HD records (the body drawn twice, one shadow); weapon, effect and icon layers come on top. Human sheets have 1 to 5 pieces a frame, monsters 1 or 2, a few 6 to 8 (V, shape files).

## Open questions

? the number of quads, records and vertices a unit takes in play; ? what the vertex copy does past the end of its buffer.
