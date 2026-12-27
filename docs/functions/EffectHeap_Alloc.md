# EffectHeap_Alloc

- **Address:** `0x14038DBDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t *EffectHeap_Alloc(uint32_t size, int32_t list)`
- **Callers:** EffectPools_Init, the effect callbacks (EffectCb_*), the sprites' piece lists
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a block from the effect heap.

## Behavior

- V: the block's size is the wanted one plus a 16-byte header, rounded up to 16 bytes; sizes are kept as 16-bit counts of 16 bytes.
- V: first fit on the circular free list from the rover 0x143C51D90; a larger free block gives its end.
- V: there is no answer for a full heap: with no free block large enough the search goes round the list for ever.
- V: the new block is put at the head of the list of live blocks 0x143C51DA0 + 16 x list; the pointer returned is behind the header.
- V: the heap is the memory from the picture at the end of the loaded effect file (qword_1411A3840, already copied to the video page) up to 0x141982E00. Effect_RunStateMachine makes it one block, whose size is kept at 0x143C51EB8.

## Referenced by

- Called by: [EffectPools_Init](EffectPools_Init.md)
- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md)

## Notes

Source: exe code read 2026-12-26. The other half is EffectHeap_Free.

## Open questions

none.
