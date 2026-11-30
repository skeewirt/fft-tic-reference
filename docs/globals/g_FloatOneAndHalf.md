# g_FloatOneAndHalf

- **Kind:** global
- **Address:** `0x140722E0C`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `float`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The read-only float 1.5 the code multiplies by: among its 13 code references, Battle_AwardUnitJp's equipment JP Boost (mulss at 0x1402835F3).

## Behavior

- V: the four bytes are 1.5f (0x3FC00000); IDA lists 13 code references.
- V: Battle_AwardUnitJp converts the award to a float, multiplies by it and truncates (cvttss2si), so the equipment boost rounds down.

## Open questions

None recorded.
