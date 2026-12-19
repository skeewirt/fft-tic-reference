# TileOverlay_Update

- **Address:** `0x1400D94F8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TileOverlay_Update(TileOverlay *obj)`
- **Callers:** not recorded
- **Callees:** BattleState_AllowsMouseSelect

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame update of the tile overlay: redraw on a battle state change, cursor tile marks.

## Behavior

- V: on a battle state change into a state whose bit in the +6192 state set is set, +6188 = 1 (redraw is requested); it also handles the cursor tile marks and calls BattleState_AllowsMouseSelect (read in part).

## State touched

- Calls: [BattleState_AllowsMouseSelect](BattleState_AllowsMouseSelect.md)

## Referenced by

- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md), [TileMarkObjectLayout](../behaviors/TileMarkObjectLayout.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

? the rest of the function (read in part).
