# Ai_TakeLowestTargetTile

- **Address:** `0x1403893E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_TakeLowestTargetTile(void)`
- **Callers:** Ai_SearchTargetTiles
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the target tile of the lowest worth out of the target set and makes it g_AiTargetTile.

## Behavior

- V: worth as in Ai_ChooseReachTile; the last of equals in scan order wins (<=). One fewer target left (byte_14187235C). Returns the tile's y.

## Referenced by

- Called by: [Ai_SearchTargetTiles](Ai_SearchTargetTiles.md)

## Open questions

None recorded.
