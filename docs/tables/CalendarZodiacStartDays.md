# CalendarZodiacStartDays

- **Kind:** table
- **Area:** [Math](../areas/math.md)
- **Storage:** Executable
- **Address:** `0x14067E1B0`
- **Rows:** 12 rows of 2 bytes
- **Keyed by:** rank of the day of the year
- **Read by:** [Calendar_ZodiacIndexFromDayOfYear](../functions/Calendar_ZodiacIndexFromDayOfYear.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Twelve 16-bit day-of-year thresholds, one per zodiac sign start. Calendar_ZodiacIndexFromDayOfYear counts how many the day has reached and rotates that count by 9 into a sign index. Verdict: designer-data.

## Behavior

- V: the only reader is Calendar_ZodiacIndexFromDayOfYear (the comparison is at 0x140279334); the loop ends at the address 24 bytes after the start.
- V: the day of the year is built by the caller from the days-before-month table plus the day (Unit_ApplySpawnRecord).

## Open questions

? which sign each index stands for.
