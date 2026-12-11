# ShopVoice_PickKey

- **Address:** `0x1401E2EDC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ShopVoice_PickKey(uint8_t *state, int key)`
- **Callers:** ShopVoice_Resolve
- **Callees:** NxdRegistry_Find, NxdTable_GetSetEntries, NxdEntry_GetRow, sub_1401E8AF4, sub_140028D80

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks one voice key of a ShopVoice set at random, never the one used last time.

## Behavior

- V: gets the set of ShopVoice (nxd 178) rows for the key, skips the row whose dword +8 (column scion_labels) equals the last used key kept at state +40, collects the dword +8 of the others, picks one with the global xorshift, stores it at state +40 and returns it.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [ShopVoice_Resolve](ShopVoice_Resolve.md)
- Observed behaviours: [ShopVoiceLineHasVoiceFlag](../behaviors/ShopVoiceLineHasVoiceFlag.md)

## Notes

Name is ours. Reads ShopVoice +8.

## Open questions

None recorded.
