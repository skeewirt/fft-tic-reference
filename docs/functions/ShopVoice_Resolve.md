# ShopVoice_Resolve

- **Address:** `0x1401E2E08`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ShopVoice_Resolve(uint8_t *state, int key, ..., uint8_t *outHasVoice)`
- **Callers:** sub_1402C4550 (shop item), sub_1402D5454
- **Callees:** ShopVoice_PickKey, NxdTable_GetEntryByKeys2, NxdEntry_GetRow, NxdRegistry_Find, sub_1401E3390, sub_1401E34C8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses a shop keeper voice line and reports whether it has a voice.

## Behavior

- V: the key goes through ShopVoice_PickKey, then through sub_1401E3390 and sub_1401E34C8; the (key, 0) sub-row of ShopVoice is then fetched and its byte +12 (column voiced, 0x1401E2EC5) is stored in *outHasVoice. The layout calls the column a float; the code reads a byte, and the 11 non-zero stock rows hold the float pattern for 1.0e-45, i.e. byte 1 (M).
- V: the callers (the shop item list and sub_1402D5454) set the per-channel voice-pending byte g_CharaRenderMgr + 664 x channel + 12069 to 1 when the result byte is non-zero; EventMessage_ShowBalloon plays the channel's voice only when it is set and clears it after.

## State touched

- Calls: [ShopVoice_PickKey](ShopVoice_PickKey.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [NxdRegistry_Find](NxdRegistry_Find.md)

## Referenced by

- Observed behaviours: [ShopVoiceLineHasVoiceFlag](../behaviors/ShopVoiceLineHasVoiceFlag.md)

## Notes

Name is ours. Reads ShopVoice +8 and +12.

## Open questions

None recorded.
