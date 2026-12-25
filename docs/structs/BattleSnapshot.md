# BattleSnapshot

- **Kind:** structure
- **Area:** [Save data](../areas/save-data.md)
- **Size:** 668112 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 668,112-byte battle image a kind-1 resume entry carries, built at 0x1408167A0: a battle context, the event state, the drawing units with their looks and palettes, the 21 x 512-byte unit records, several per-unit arrays and lists, and blocks of map, scene, party and AI state.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="context"></a>`0x0` | context | `24 + 16 bytes` | V | Battle entry context: a pointer plus seven scene variables and an argument dword. |
| <a id="results_block"></a>`0x28` | results_block | `688 bytes` | V | Written by sub_140302D60: among other things the KO counts of the 21 records, through 21 entries of 18 bytes at block +0xD8 (the first dword of each; clamped to 9999 on restore). |
| <a id="event_state"></a>`0x2E0` | event_state | `0x3668` | V | The event state (EventState_SaveRestore). Its per-unit rows are indexed by the drawing slot. |
| <a id="sub_object_2"></a>`0x3948` | sub_object_2 | `0x400` | V | A 1 KB sub-object built by the same constructor; 45 nonzero bytes in the observed capture. |
| <a id="block_a"></a>`0x3D51` | block_a | `0x2800` | V | A 10,240-byte event-script file image (the buffer at 0x140D3CD50); item and job ids appear only as operands inside the script bytecode. |
| <a id="block_b"></a>`0x6552` | block_b | `0x6EE` | V | 887 u16 values: a per-map word table built from 24-byte static map records and indexed by scene variable 39; identical in all 24 payloads checked. |
| <a id="scene_units_block"></a>`0x6C48` | scene_units_block | `block` | V | SceneUnits_SaveRestore's block: the 16 scene units at +0x70F8 (16 x 0x548), the 15 look pool records at +0xC660 (15 x 0x32D6), the uploaded palette image at +0x76FD0 (0x1C00) and the palette manager at +0x78BD0 (0x86DC). |
| <a id="look_pool_index"></a>`0xC5B8` | look_pool_index | `int32[21]` | V | g_UnitLookPoolIndex itself: it lies inside the captured region, so it is saved without a copy. |
| <a id="scene_slot_index"></a>`0xC60C` | scene_slot_index | `int32[21]` | V | g_UnitSceneSlotIndex, saved the same way; it ends where the look pool's copy begins. |
| <a id="unit_records"></a>`0x81994` | unit_records | `unit_record[21]` | V | 21 x 512 bytes from g_BattleUnitTable: job at +3, skillsets at +18/+19, abilities at +20/+22/+24, seven item words at +26..+39, name key at +508. |
| <a id="block_c"></a>`0x844B0` | block_c | `0x1000` | V | 512 eight-byte tile records of the battle map, indexed x + y * width; flag and movement-cost bytes only. |
| <a id="extra_capture"></a>`0x8DA04` | extra_capture | `0xBB8` | V | 3,000 bytes copied from 0x14114A4F0: 12-byte-ish entries with fill words; no id field identified. |
| <a id="battle_unit_list"></a>`0x9319C` | battle_unit_list | `21 x 640` | V | The menus' unit list records (0x143C46770). |
| <a id="party_records"></a>`0x9668A` | party_records | `55 x 640` | V | g_PartyUnitRecords. |
| <a id="block_d"></a>`0x91834` | block_d | `0x5E8` | V | Nine 168-byte scene-task data slots at 0x14114B150; captured but never restored. |
| <a id="no_work_copy"></a>`0x994EC` | no_work_copy | `(none)` | V | No slot work copy ends the snapshot: from +0x994EC the bytes are zero in every observed battle entry (no slot header), and block E lies inside that range at +0xA0418. An earlier reading that the last 40,164 bytes repeat the work copy was wrong. |
| <a id="block_e"></a>`0xA0418` | block_e | `0x19D0` | V | The battle action state at 0x1418716A0: the current action word at +2 (an ability id masked to 10 bits), unit and action flags, and the wide action tables. |

## Behavior

- V: an earlier reading counted a span of 501,656 bytes as never written; that is SceneUnits_SaveRestore's block, which the capture does write. Inside it, +0x3C0EA..+0x76DC8 (240,862 bytes) has no writer in that function and no direct address reference in the code.
- V: the per-unit parts are sized for 21 records (the unit records 0x2A00 bytes, the list records 0x3480) and the drawing parts for 16 scene units and 15 looks; each part is followed by other data.
- V: the restore reads 117 sites; block D has no restore site and is reloaded by the scene-task path instead of from the image.
- V: the unit records hold 147 equipment words; the action word stores an ability id and an item use derives the item as the action number minus 128. The unit list and party records further on were not checked for ids.
- V: the image holds absolute pointers (the context pointer and a heap pointer at the start of the body), so it is a same-build snapshot and not a portable format.
- I: blocks A, B, D and E carry no object id of their own because their writers are scene, map and action code rather than item or job stores; block C is a tile table.

## Notes

An earlier reading placed block E at 0x9F418. The capture's destination for 0x1418716A0 lands at g_BattleState + 0xA0418 and ends exactly where the tail fields begin, so 0xA0418 is the block and the older offset is 4,100 bytes of stale data.

## Open questions

? the shape of the 20 x 512-byte block at 0x3D51 (zero in the observed capture); ? the role of the 3,000-byte capture; ? the id content of block B's high bits and of block E's inner tables.
