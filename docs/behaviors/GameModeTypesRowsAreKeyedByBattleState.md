# GameModeTypesRowsAreKeyedByBattleState

- **Kind:** observed behaviour
- **Scope:** engine (battle state switches)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleState_AllowsMouseSelect](../functions/BattleState_AllowsMouseSelect.md), [TurnPanel_ApplyStateVisibility](../functions/TurnPanel_ApplyStateVisibility.md), [TurnPanel_HandleChangeDisplay](../functions/TurnPanel_HandleChangeDisplay.md), [BattleCamera_FollowStep](../functions/BattleCamera_FollowStep.md), [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [TurnPanel_CycleStatusIcons](../functions/TurnPanel_CycleStatusIcons.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

GameModeTypes has one row per battle state (0 to 105); its columns are per-state switches read by the mouse, camera, turn panel, tile overlay and timeline code.

## Behavior

- V: mouse_select (+0x0C) 1 = the mouse may select, 2 = only when the acting unit allows it (BattleState_AllowsMouseSelect).
- V: shows_turn_panel (+0x11), camera_dead_zone (+0x13), hides_tile_marks (+0x14) and change_display (+0x15) are read by the functions in 'affects'.
- V: the flag at +0x04 only decides, as the 19th argument of the turn panel entry fill, whether an entry's status-icon cycle counter is reset; nothing else reads it.
- V: timeline_refresh (+0x08) 1 sets g_TimelineRefreshMask to -1, 2 sets bits 0..20 (sub_140210AF0); refresh_turn_panels (+0x12) non-zero sets g_TurnPanelRefreshMask to -1.

## Open questions

? the columns unknown00 and the byte at +0x17.
