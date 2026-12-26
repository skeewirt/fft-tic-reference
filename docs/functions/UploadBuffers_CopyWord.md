# UploadBuffers_CopyWord

- **Address:** `0x14004F654`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void UploadBuffers_CopyWord(UploadBufferManager *m, uint32_t thread, uint32_t word)`
- **Callers:** sub_14004F57C (0x14004F604; each job thread takes the next word until none is left)
- **Callees:** Mem_Free

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the copy commands of up to 64 written buffers: each from its upload memory to the graphics card, whole.

## Behavior

- V: an entry of the manager's table (+0x10A70) has 56 bytes: +0 and +8 the resource on the card for each half, +0x18 the upload memory, +0x28 and +0x2A two 16-bit counts of a texture's parts, +0x2C the size of a half, +0x30 the layout of a texture's parts (0 for a buffer).
- V: a buffer gets one copy command (0x14004F901): from half x size in the upload memory, size bytes. Neither what was written this frame nor how much is asked.
- V: a texture gets one copy command a part.
- V: an entry given back since (a bit at +0x10C58) is let go here; an entry with its bit at +0x10C50 set is passed over. Both are noted in +0x10A60.

## State touched

- Calls: [Mem_Free](Mem_Free.md)
- Reads: [g_Application](../globals/g_Application.md)

## Referenced by

- Observed behaviours: [AWrittenBufferIsCopiedWholeEveryFrame](../behaviors/AWrittenBufferIsCopiedWholeEveryFrame.md)

## Notes

Name is ours. Source: exe code read 2026-12-26. 775 bytes, read whole.

## Open questions

? who takes the bit at +0x10C50 off again.
