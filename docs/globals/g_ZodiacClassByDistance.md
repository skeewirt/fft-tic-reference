# g_ZodiacClassByDistance

- **Kind:** global
- **Address:** `0x140682F20`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Type:** `uint8[12]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The zodiac class of two signs by their distance 0..11: 0, 0, 0, 1, 2, 0, 3, 0, 2, 1, 0, 0 (0 neutral, 1 bad, 2 good, 3 opposite).

## Behavior

- V: read by Formula_Zodiac (0x1403051CE) and Zodiac_PairClass (0x1403052AD); class 3 is turned into 5, or 1 with a monster.

## Notes

Read-only data (.rdata).

## Open questions

None recorded.
