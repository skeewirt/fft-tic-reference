# EventSprite_LoadTask

- **Address:** `0x140233EA0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventSprite_LoadTask(void)`
- **Callers:** Started as a task entry by EventScript_Run for opcode 0x58
- **Callees:** GameData_ReadSectors, SceneTask_WaitFrame, SceneTask_Terminate, `ResourcePool_AllocBlocks` (allocate), `sub_1402F3A04` (free), the file helpers `sub_1403D2004`, `sub_1403D21F0`, `sub_1403D2358`, `sub_1403D21C8`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The task started by event opcode 0x58: loads the sprite data for an event character into memory for one of two display sides, then ends.

## Behavior

- V: reads two values from its task block: a side number (0 or 1) and a sprite id, which the interpreter stored there before the task ran.
- V: allocates a 30,720-byte buffer and reads 15 sectors of data kind 44 for that sprite id with GameData_ReadSectors (start sector = 15 * sprite id).
- V: for the sprite ids 35, 61, 96, 112 and 135 it also reads a texture file named `fftpack/spr/evtchr/evtchr_<id>.tex` into the buffer at offset 2432 (28,288 bytes).
- V: when the graphics level (g_GraphicsLevel) is at least 2.0 and the dword at 0x142E7FC88 is non-zero, it names the block's HD picture for the side: HD sheet slot 11 + side (0x142E7FE98) = 1, slot 16 + side (0x142E7FEAC) = EventSpriteHdTextures[n], the dword at 0x142E7FEF4 + 4 x side = that value + 140, and the dword at 0x142E801E8 + 4 x side = n.
- V: stores the side in `dword_140D40818` and the buffer in `qword_140D40820`, waits one frame, frees the buffer and ends through SceneTask_Terminate.
- V: the .tex file replaces the block's picture and tail (28,288 bytes = 221 rows of the 4-bit picture; format EvtchrBlock).
- V: the next frame EventSprite_CopyToPage (run from the event scene's per-frame requests) copies the block into extra page `side`.
- V: its buffer is the first whose in-use word is 0, which need not go with the page a unit takes (the first whose owner is 255, see SceneUnit_LoadExtraPage).

## State touched

- Calls: [GameData_ReadSectors](GameData_ReadSectors.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [SceneTask_Terminate](SceneTask_Terminate.md), [ResourcePool_AllocBlocks](ResourcePool_AllocBlocks.md)

## Referenced by

- Observed behaviours: [EventSpritesInStockScripts](../behaviors/EventSpritesInStockScripts.md)
- Reads file formats: [EvtchrBlock](../formats/EvtchrBlock.md)
- Reads tables: [EventSpriteHdTextures](../tables/EventSpriteHdTextures.md)
- Started by event opcodes: [0x58](../opcodes/README.md)

## Notes

The opcode record for 0x58 (data/opcodes.jsonl) points here through `starts_task`. Data kind 44 is fftpack/event_evtchr_bin.bin: 143 blocks of 30,720 bytes (format EvtchrBlock). Re-read 2026-12-06.

## Open questions

? what the HD slot value + 140 holds for an event sprite.
