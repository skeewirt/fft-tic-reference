# CursorTile_ProjectToScreen

- **Address:** `0x14026FEC8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void CursorTile_ProjectToScreen(...)`
- **Callers:** not recorded
- **Callees:** sub_1400D31CC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Projects the cursor tile's centre to the screen and stores it for the camera dead-zone test.

## Behavior

- V: writes word_140C6B310 and word_140C6B2B8 = the cursor tile's position (28x + 14, height, 28y + 14) projected by sub_1400D31CC.
- I: the two words are the screen x and y read by BattleCamera_FollowStep.

## State touched

- Writes: [g_CursorTileScreenX](../globals/g_CursorTileScreenX.md), [g_CursorTileScreenY](../globals/g_CursorTileScreenY.md)

## Referenced by

- Observed behaviours: [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
