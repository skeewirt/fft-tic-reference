# ContinuousConfirmAddon

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 1040 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The continuous-battle confirm screen (UIAddonFFTOBattleContinuous): the nodes it binds, its button layout, the marker animation state and the kept ContinuousSortieConfirm entry.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="root"></a>`0x30` | root | `pointer` | V | Root component. |
| <a id="battle_title"></a>`0x38` | battle_title | `pointer` | V | Node 'BattleTitle'. |
| <a id="continuous_battle"></a>`0x40` | continuous_battle | `pointer` | V | Node 'ContinuousBattle'. |
| <a id="warning_window"></a>`0x48` | warning_window | `pointer` | V | Node 'WarningWindow'. |
| <a id="dot_bg"></a>`0x50` | dot_bg | `pointer` | V | Node 'DotBG'. |
| <a id="buttons"></a>`0x58` | buttons | `pointer[4]` | V | Nodes 'Button01' to 'Button04' under 'MenuButton' (+152) (+88 to +112 in decimal in the code). |
| <a id="title"></a>`0x78` | title | `pointer` | V | Node 'Title' (decimal +120). |
| <a id="map"></a>`0x80` | map | `pointer` | V | Node 'Map' (decimal +128). |
| <a id="map_all"></a>`0x88` | map_all | `pointer` | V | Node 'MapAll' (decimal +136); the timeline of the row's continuous_battle_timeline plays on it. |
| <a id="map_picture"></a>`0x90` | map_picture | `pointer` | V | The map picture node named by the row's continuous_battle_timeline (decimal +144). |
| <a id="menu_button"></a>`0x98` | menu_button | `pointer` | V | Node 'MenuButton' (decimal +152). |
| <a id="place_title"></a>`0xA0` | place_title | `pointer` | V | Node 'PlaceTitle' (decimal +160). |
| <a id="battle_map_title"></a>`0xA8` | battle_map_title | `pointer` | V | Node 'BattleMapTitle' (decimal +168). |
| <a id="battle_title_text"></a>`0xB0` | battle_title_text | `pointer` | V | Node 'BattleTitleText' (decimal +176). |
| <a id="unit_part_a"></a>`0xB8` | unit_part_a | `pointer` | V | A 'Unit' part of the map (the party marker; decimal +184). |
| <a id="unit_part_b"></a>`0xC0` | unit_part_b | `pointer` | V | The second 'Unit' part (decimal +192). |
| <a id="confirm_helper"></a>`0xC8` | confirm_helper | `pointer` | V | Confirm window helper (decimal +200), used through sub_14029C128 and sub_14029C2C4. |
| <a id="radio_menu"></a>`0x280` | radio_menu | `pointer` | V | Radio button menu (decimal +640). |
| <a id="button_layout_count"></a>`0x3A8` | button_layout_count | `uint8` | V | Number of buttons of the layout ('Button%02u'; decimal +936). |
| <a id="dialog_id"></a>`0x3AC` | dialog_id | `int32` | V | Dialog id of the confirm window: 88 when battle_number is 1, else 89 (decimal +940). |
| <a id="chosen_position_key"></a>`0x3B4` | chosen_position_key | `int32` | V | The continuous_battle_timelines_3 (+0x18) entry of the chosen route (decimal +948). |
| <a id="marker_last_x"></a>`0x3B8` | marker_last_x | `int32` | V | Last sampled marker position, x (decimal +952), for the motion angle. |
| <a id="marker_last_y"></a>`0x3BC` | marker_last_y | `int32` | V | Last sampled marker position, y (decimal +956). |
| <a id="marker_anim"></a>`0x3C0` | marker_anim | `struct` | V | Marker sprite animation state used by MarkerSprite_Animate (decimal +960). |
| <a id="row_entry"></a>`0x3D0` | row_entry | `pointer` | V | The kept ContinuousSortieConfirm entry (decimal +976); every method reads the row through it. |
| <a id="frame_counter"></a>`0x3D8` | frame_counter | `int32` | V | Frame counter (every 8 frames the marker angle is resampled; decimal +984). |
| <a id="marker_angle"></a>`0x3DC` | marker_angle | `int32` | V | Current marker angle in degrees (decimal +988). |
| <a id="point_state_name_a"></a>`0x3E0` | point_state_name_a | `pointer` | V | Name of a kept point state (decimal +992); matched by event 0x26 in ContinuousConfirm_OnEvent. |
| <a id="point_state_name_b"></a>`0x3E8` | point_state_name_b | `pointer` | V | Name of the second kept point state (decimal +1000). |

## Behavior

- V: the member nodes are bound by ContinuousConfirm_Bind and the constructor ContinuousConfirm_Construct; the screen's methods are listed in the flow ContinuousBattleConfirmScreen.

## Notes

Offsets are given in hex; the notes' decimal offsets are in the text where they help to find the code.

## Open questions

? what the object holds between the listed members.
