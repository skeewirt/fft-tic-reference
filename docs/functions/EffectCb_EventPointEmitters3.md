# EffectCb_EventPointEmitters3

- **Address:** `0x14035E3A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_EventPointEmitters3(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectEmitter_Spawn, sub_14038DBDC, EventWork_RunCommand

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

As EffectCb_EventPointEmitters, an effect that shoots from the points of the moving pieces of a battle map, with a point for each of the first three emitter types only.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): identical to EffectCb_EventPointEmitters: allocates 512 bytes, stores it in qword_140DE2B98, runs EventWork_RunCommand(128, 1..6, 1, 1); state 2.
- V (state 2): unless paused or step bit 2 set, loops over the 16 emitter records; a record with type (word +96) 1..3 and age in range spawns an emitter at the cell chosen by the byte pair table at 0x14071F058 (cells at index 8, 12 and 16 of the 16-byte rows).
- V (state 3): frees the buffer and clears qword_140DE2B98.
- V: nothing.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EventWork_RunCommand](EventWork_RunCommand.md)

## Referenced by

- Observed behaviours: [MapPiecesHavePointsForEffects](../behaviors/MapPiecesHavePointsForEffects.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14035E3A8). Callback ids: 161; V (data): only effect 464 uses it (event effect 538, the story event 323). Shorter copy of EffectCb_EventPointEmitters (3 types instead of 14).

## Open questions

? what effect 464 shows on screen.
