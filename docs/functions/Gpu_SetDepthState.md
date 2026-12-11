# Gpu_SetDepthState

- **Address:** `0x1403D13C8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void Gpu_SetDepthState(void *drawList, bool depthTest, bool depthWrite, int compareFunc)`
- **Callers:** DrawList_Submit
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the depth state of the current draw: depth test on or off, depth write on or off and the compare function, packed into the low five bits of the thread's render-state word; nothing is written when the state is already the same.

## Behavior

- V: does nothing when the draw list's +8 is null.
- V: the state word is the qword at +104 of the per-thread render context (thread-local storage, +56): bit 0 = depth test, bit 1 = depth write, bits 2..4 = compare function.
- V: with depth test on the new bits are 1 | (compare & 7) << 2, plus 2 when depth write is on; with depth test off the low five bits become 0x04 (the value -28 masked to five bits).
- V: DrawList_Submit calls it with the depth test byte (+0x14), the depth write byte (+0x15) and the compare function (+0x10) of a CharaRendererLayerStates record.

## Notes

Name is ours (the database had no name for it). The meaning of the bits follows the call from the layer state table and the way the bits are packed; the graphics interface behind the word was not followed.

## Open questions

? which compare function each value 0..7 stands for.
