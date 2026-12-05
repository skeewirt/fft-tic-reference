# NxdDataGameModeTypesRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.game_mode_types table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="turn_panel_mode"></a>`0x4` | turn_panel_mode | `int32` | V | Read in the code: TurnPanel_SetUnitPanel reads it for the current battle state: 4 skips refilling the unit's turn panel; otherwise it sets the panel entry's flag (0 always, 2 / 3 when the panel's unit is not / is player-controlled, 6 / 8 when the acting unit is / is not, 1, 5, 7 never), and a flag that drops from 1 to 0 restarts the entry's status-icon cycle. Observed in the stock rows: 0 to 6, 4 distinct values. |
| <a id="timeline_refresh"></a>`0x8` | timeline_refresh | `int32` | V | Read in the code: Each battle frame in this state requests a Combat Timeline refresh: 1 = full rebuild, 2 = every unit's entry; 0 = none. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="mouse_select"></a>`0xC` | mouse_select | `int32` | V | Read in the code: Whether the mouse may pick tiles and units in this state: 0 no, 1 yes, 2 only when the acting unit's node has +340 bit 3. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="fast_forward"></a>`0x10` | fast_forward | `uint8` | V | Read in the code: Whether fast-forward is allowed in this battle state. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="shows_turn_panel"></a>`0x11` | shows_turn_panel | `uint8` | V | Read in the code: Shows (scale 1) or hides (scale 0) the battle turn panel and sets the visible flag of the screen's next addon. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="refresh_turn_panels"></a>`0x12` | refresh_turn_panels | `uint8` | V | Read in the code: Each battle frame in this state requests a refresh of every unit's turn panel. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="camera_dead_zone"></a>`0x13` | camera_dead_zone | `uint8` | V | Read in the code: The camera does not chase the cursor while the cursor's screen position stays in a central box, chases it slowly in a wider box, and normally outside. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="hides_tile_marks"></a>`0x14` | hides_tile_marks | `uint8` | V | Read in the code: In this state the marked-tile overlay (tile mark kind 13, overlay 17) is not shown, and entering the state forces a redraw of the tile overlays. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="change_display"></a>`0x15` | change_display | `uint8` | V | Read in the code: The 'change display' input (action 202) cycles the turn panel's display mode 0 -> 1 -> 2 in this state. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="mouse_unit_hit"></a>`0x16` | mouse_unit_hit | `uint8` | V | Read in the code: The mouse hit test also checks each unit's body collision area in this state. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown17"></a>`0x17` | unknown17 | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [GameModeTypes](../tables/GameModeTypes.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
