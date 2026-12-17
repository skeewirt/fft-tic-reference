# AiSeesSixteenColumnsAndEighteenRows

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_BuildReachRows](../functions/Ai_BuildReachRows.md), [Ai_BuildTargetTileMasks](../functions/Ai_BuildTargetTileMasks.md), [RangeOverlay_BuildRowMasks](../functions/RangeOverlay_BuildRowMasks.md), [Ai_TryTargetTile](../functions/Ai_TryTargetTile.md), [g_AiReachRows](../globals/g_AiReachRows.md), [g_AiOverlayRows](../globals/g_AiOverlayRows.md), [g_AiTargetRows](../globals/g_AiTargetRows.md), [g_AiWorkRows](../globals/g_AiWorkRows.md), [g_AiMapSize](../globals/g_AiMapSize.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle AI counts tiles as bits, 16 a row and 18 rows a level. It never goes to a tile with x 16 or more, and aims at nobody who stands there.

## Behavior

- V: a tile is the bit 0x8000 >> x of a 16-bit word, so x 16 and more is no bit at all. 14 functions read or write these words (91 instructions).
- V (seen live 2026-12-17, a grid of 18 x 13): six enemies came for a unit at (17, 4) and all stopped at x 15. At (16, 5), with enemies on (15, 5) and (15, 4), it was not attacked in four rounds; at (15, 3) it was attacked in the first.
- V: the rows are written for every y of the map. From row 18 on those of the ground level fall into the words of the upper level, and those of the upper level into the next table.
- V (data): column 16 of map 55 lies outside these words in the stock game; no stock map is deeper than 18.

## Open questions

? what the AI does in play on a map deeper than 18 tiles: read, not tried.
