# g_ZodiacClassPercent

- **Kind:** global
- **Address:** `0x140723720`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Type:** `int32[4]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The zodiac percent of classes 0..3: 100, 75, 125, 100 (classes 4 and 5 are the immediates 50 and 150 beside its two readers).

## Behavior

- V: read whole into the stack by Formula_Zodiac (0x1403051F3) and BattleUI_SetZodiacPercent (0x1400E5311).

## Notes

Read-only data (.rdata). Class 3 never reaches it (it is turned into 5 or 1 first).

## Open questions

None recorded.
