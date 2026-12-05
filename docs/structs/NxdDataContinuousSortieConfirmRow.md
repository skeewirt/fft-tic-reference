# NxdDataContinuousSortieConfirmRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 108 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.continuous_sortie_confirm table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="user_situation"></a>`0x4` | user_situation | `int32` | V | Read in the code: The confirm screen uses the first sub-row of the key whose UserSituation holds (0 = always). Observed in the stock rows: 0 to 1210, 3 distinct values. |
| <a id="continuous_battle_timelines"></a>`0x8` | continuous_battle_timelines | `int32[] {int32 offset; uint32 count}` | V | Read in the code: One ContinuousBattleTimeline key per choice button: the named state of the map node is played while the menu cursor is on that button. Observed in the stock rows: 8 distinct values. |
| <a id="continuous_battle_timelines_2"></a>`0x10` | continuous_battle_timelines_2 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Element 0 is a ContinuousBattleTimeline key whose state is played on the map node when the screen opens (the party marker's starting 'Position..' state). Observed in the stock rows: 8 distinct values. |
| <a id="continuous_battle_timelines_3"></a>`0x18` | continuous_battle_timelines_3 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Per choice, the ContinuousBattleTimeline state ('Position..') played on the map node once the move animation of the confirmed choice has finished. Observed in the stock rows: 6 distinct values. |
| <a id="continuous_battle_timelines_4"></a>`0x20` | continuous_battle_timelines_4 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Per choice, the ContinuousBattleTimeline state ('Move..') played on the map node when a battle button is confirmed; the screen waits until none of them is still playing. Observed in the stock rows: 8 distinct values. |
| <a id="button_texts"></a>`0x28` | button_texts | `int32[] {int32 offset; uint32 count}` | V | Read in the code: UI text lines of the screen's choice buttons; with none the single button reads 'Commence Battle' (line 1522). Observed in the stock rows: 2 distinct values. |
| <a id="place_name"></a>`0x30` | place_name | `int32` | V | Read in the code: PlaceName key shown as the place title of the screen (and the first line of the map title label). Observed in the stock rows: 0 to 1220, 9 distinct values. |
| <a id="place_name_2"></a>`0x34` | place_name_2 | `int32` | V | Read in the code: PlaceName key of the battle map, shown as the map title of the screen, as the second line of the map title label (when the row has no +0x60 list) and in the save list for a save made between battles. Observed in the stock rows: 0 to 39100, 26 distinct values. |
| <a id="place_names"></a>`0x38` | place_names | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Per choice, the PlaceName shown on the route point's name label. Observed in the stock rows: 26 distinct values. |
| <a id="continuous_battle_timeline"></a>`0x40` | continuous_battle_timeline | `int32` | V | Read in the code: ContinuousBattleTimeline key naming the map picture node ('MapA'..'MapH') under 'MapAll'; the route points, marker and moves are played on that node. Observed in the stock rows: 0 to 9, 10 distinct values. |
| <a id="continuous_battle_timeline_2"></a>`0x44` | continuous_battle_timeline_2 | `int32` | V | Read in the code: ContinuousBattleTimeline key of the 'Stay..' state played on the map node while the menu cursor is on the last ('Save Progress') button. Observed in the stock rows: 0 to 38, 7 distinct values. |
| <a id="continuous_battle_timelines_5"></a>`0x48` | continuous_battle_timelines_5 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Per choice, the ContinuousBattleTimeline key naming the route point node: the marker turns toward it and its name label is filled. Observed in the stock rows: 7 distinct values. |
| <a id="background_part"></a>`0x50` | background_part | `int32` | V | Read in the code: Written into the 'ImgBG' image part's part/frame index (+248), which selects the background picture. Observed in the stock rows: 0 to 9, 10 distinct values. |
| <a id="marker_angle"></a>`0x54` | marker_angle | `int32` | V | Read in the code: Direction in degrees of the party marker on the map; turned into one of 8 sprite directions. Observed in the stock rows: -135 to 135, 4 distinct values. |
| <a id="bgm_transition"></a>`0x58` | bgm_transition | `int32` | V | Read in the code: BGMTransition key started when the screen's layout is ready (first time) and ended by the screen's update when it leaves. Observed in the stock rows: 2 to 12, 2 distinct values. |
| <a id="title_text"></a>`0x5C` | title_text | `int32` | V | Read in the code: UI text line of the sequence title ('Battle at ...'); when non-zero the screen opens with 'ShowTitle', otherwise with 'Show'. Observed in the stock rows: 0 to 3923, 10 distinct values. |
| <a id="place_names_2"></a>`0x60` | place_names_2 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Per choice, the PlaceName used as the second line of the map title label instead of +0x34. Observed in the stock rows: 2 distinct values. |
| <a id="battle_number"></a>`0x68` | battle_number | `uint8` | V | Read in the code: Value 1: the screen has no 'Save Progress' button and its confirm dialog is 88 instead of 89, and when the screen is opened event variable 39 is written 0, dword_142FF9F04 = 1 and sub_1402B8690 runs. Observed in the stock rows: 0 to 5, 6 distinct values. |
| <a id="turn_with_motion"></a>`0x69` | turn_with_motion | `uint8` | V | Read in the code: Non-zero makes the party marker face the way it is moving (direction recomputed every 8 frames); zero makes it face +0x54. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="unknown6a"></a>`0x6A` | unknown6a | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown6b"></a>`0x6B` | unknown6b | `uint8` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataContinuousSortieConfirm](../tables/NxdDataContinuousSortieConfirm.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
