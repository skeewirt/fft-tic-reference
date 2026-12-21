# g_BattleCursorTileX

- **Kind:** global
- **Address:** `0x140C6AFB8`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `int`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The x of the battle tile cursor: the tile the player points at on the move, target and deployment screens, and the tile the timeline focus reads the unit from.

## Behavior

- V: seen live: it follows each pad step on the move screen; the tile-field reader of the battle list reads the tile under the cursor from it, with g_BattleCursorTileY and g_BattleCursorLayer.

## Open questions

None recorded.
