# EffectModel_Draw

- **Address:** `0x140310CE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 EffectModel_Draw(..., unsigned __int8 modelIndex)`
- **Callers:** EffectSequence_ProjectileFlight, EffectPalette_Step, EffectSequence_ItemFlight
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one sub-effect object chosen by an index; the fifth argument is the effect kind record's parameter word, of which only the low byte is used.

## Behavior

- V: the object is the entry of the pointer table at 0x140683078 selected by the fifth argument (the parameter is an unsigned byte, so only the low byte of the word read from the effect kind record counts).
- V: the callers EffectSequence_ProjectileFlight, EffectPalette_Step and EffectSequence_ItemFlight pass that word (the call sites 0x140313674 and 0x14031589E lie in the first two callers, not in this body) from tbl_EffectKindRecords +2.

## Notes

Only the parameter is described here.

## Open questions

? what the objects of the pointer table draw.
