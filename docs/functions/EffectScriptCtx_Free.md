# EffectScriptCtx_Free

- **Address:** `0x14031A840`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScriptCtx_Free(unsigned short ctx)`
- **Callers:** EffectScript_OpKillChild
- **Callees:** sub_14038449C, EffectHeap_Free

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends an effect script context: frees its particles and buffers, clears it from its parent's child slots and puts it back on the free list.

## Behavior

- V: removes each particle of its list (+216) with sub_14038449C, frees its four buffers (EffectHeap_Free), clears its handle from the parent's (+4) four child slots when the parent is running, unlinks it from the running list into the free list and clears bit 0 of +34.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md)

## Referenced by

- Called by: [EffectScript_OpKillChild](EffectScript_OpKillChild.md)

## Notes

Name is ours (was sub_14031A840).

## Open questions

None recorded.
