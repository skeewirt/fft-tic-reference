# EffectPools_Init

- **Address:** `0x14038DD00`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int16_t EffectPools_Init(void)`
- **Callers:** Effect_RunStateMachine
- **Callees:** EffectHeap_Alloc

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets up the working memory of a battle effect before its script starts: the script contexts, the particles, the sprite nodes and the ring its draw packets are written to.

## Behavior

- V: runs after the caller has made the effect's heap one free block again (state 3 of Effect_RunStateMachine, and state 6, which starts the same file's script anew).
- V: takes 0x10000 bytes of the heap for the packets' ring (pointer 0x143C51C60, place 0x143C51C54 = 0) and 0xD000 bytes for the particles.
- V: links the particles, 512 of 104 bytes, by their first two qwords (previous, next); the first free one is the pointer 0x141D3B5F0 and the last one's next is 0. The counts at 0x141D3B5E8 (in use) and 0x141D3B5BC (most in use) start at 0.
- V: links the sprite nodes, 512 of 48 bytes from 0x141D345D0, by words (previous +0, next +2): node 0 heads those in use, the word 0x141D330DA is the first free one (1).
- V: calls the function at 0x14031A6AC, which links the script contexts: 17 records of 312 bytes from 0x141D33110, of which record 0 stands for none and 1 to 16 are free.

## State touched

- Calls: [EffectHeap_Alloc](EffectHeap_Alloc.md)

## Referenced by

- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md)

## Notes

Source: exe code read 2026-12-26. Read whole. The dword 0x143C51D64 and the qword 0x143C51D68 are set to 0 here and used nowhere else.

## Open questions

none.
