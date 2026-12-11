# DrawList_ApplyStateRecord

- **Address:** `0x1403CEB3C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void DrawList_ApplyStateRecord(Renderer *renderer, char kind, void *command, int index)`
- **Callers:** DrawList_Submit (0x1403CE750, for a record of kind 7 treated as a separator)
- **Callees:** DrawList_SetSamplerFilter, DrawList_SetSamplerFlag, sub_1403CCF24

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies one state-change record of the draw list (kinds 5 to 14) to the renderer: the sampler settings of the four texture slots and a device callback.

## Behavior

- V: the record's data block is 80 bytes found through the command's tables (command +24 base, command +32 index list); the kind decides what it does.
- V: kind 5 calls sub_1403CCF24 with the block's dwords +0, +4, +0x30 and +0x34.
- V: kinds 6, 8, 10 and 12 call DrawList_SetSamplerFilter for texture slots 0, 1, 2 and 3 with (block dword +0 != 0).
- V: kinds 7, 9, 11 and 13 call DrawList_SetSamplerFlag for slots 0, 1, 2 and 3 with (block dword +0 != 0).
- V: kind 14 calls the device callback stored in the renderer (+1208, argument +1216, data +1224).

## State touched

- Calls: [DrawList_SetSamplerFilter](DrawList_SetSamplerFilter.md), [DrawList_SetSamplerFlag](DrawList_SetSamplerFlag.md)

## Notes

Name is ours (IDB: sub_1403CEB3C). Kind 7 here is the layer-separator record HdLayer_BuildPrimRecord emits: its first dword is the flag of slot 0.

## Open questions

None recorded.
