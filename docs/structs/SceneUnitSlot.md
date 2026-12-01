# SceneUnitSlot

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 1352 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the 16 scene-unit records at 0x140D30038 (stride 0x548) that SceneUnit_BuildFromQueueEntry builds for a queued unit; the code addresses it by the pointer it returns, the in-use dword sits 8 bytes before that pointer (0x140D30030 + 1352 * slot).

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="slot"></a>`0x8` | slot | `uint8` | V | The record's own slot number (0 to 15). |  |
| <a id="pool_index"></a>`0x9` | pool_index | `uint8` | V | Index of the look pool record the unit uses (0 to 14); the look slot that already exists. |  |
| <a id="sprite"></a>`0xA` | sprite | `uint8` | V | Low byte of the sprite number (the 'actor +0xA'). Readers compare it against 0xAA (four places) and use it to index the HD sheet table; SceneUnit_SyncSpriteFromPool copies it from the pool record's +1. |  |
| <a id="palette_index"></a>`0xB` | palette_index | `uint8` | I | Palette row 0 to 15 of the unit (taken from the CharShape row or the queue palette; stays 0 when the value is 16 or more). |  |
| <a id="sheet_slot"></a>`0x14` | sheet_slot | `uint16` | V | HD sheet slot: pool index + 20 for pool 0 to 8, else 17. |  |
| <a id="motion_request"></a>`0x10` | motion_request | `uint16` | V | Motion + 1 that BattleAnim_StartMotion stores for the next sequence (0 = none). |  |
| <a id="facing"></a>`0x7C` | facing | `int16` | V | Facing value BattleAnim_StartMotion stores beside the motion request; its bits 0xC00 pick the direction of the sequence's x / z offsets. |  |
| <a id="sequence"></a>`0x1FC` | sequence | `uint16` | V | The sequence the interpreter runs: motion x 2, plus 1 for the variant seen from behind (seen live 2026-11-30: a Jura Aevis ran 12 seen from the front, 13 and 7 seen from behind; a camera turn of 180 degrees changed 13 to 12). Ids 500..563 and 600..663 read two shared sequence tables instead of the unit's own. |  |
| <a id="sequence_pos"></a>`0x1FE` | sequence_pos | `uint16` | V | Byte position in the sequence (advanced by each command). |  |
| <a id="sequence_wait"></a>`0x202` | sequence_wait | `uint16` | V | Frames left before the next command (counted down once per frame; seen live). |  |
| <a id="sequence_table"></a>`0x220` | sequence_table | `pointer` | V | The unit's sequence table (a qword per sequence id + 1); recomputed from the sprite byte when a battle capture is restored. |  |
| <a id="unit"></a>`0x148` | unit | `pointer` | V | The unit record (g_PreviewUnitTable entry); its byte +444 is the unit's index 0 to 20. |  |
| <a id="confirm_result"></a>`0x194` | confirm_result | `int32` | V | The result of the target-confirm shape routine (sub_140206F90): -1 drops the confirm, 0 or 1 opens the target confirmation (battle state 25), 2 starts the charge motion, 3 and above do nothing. (sub_140206F90 finds the record of the acting slot by walking g_SceneObjectList: sub_1402607C0). | [sub_140206F90](../functions/sub_140206F90.md) |

## Behavior

- V: the sprite stays a byte here; a number of 256 or more reaches this record as its low byte.

## Referenced by

- Observed behaviours: [StandingFrameDependsOnTheViewVariant](../behaviors/StandingFrameDependsOnTheViewVariant.md)

## Open questions

None recorded.
