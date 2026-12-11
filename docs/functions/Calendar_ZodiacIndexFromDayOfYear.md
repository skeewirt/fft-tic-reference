# Calendar_ZodiacIndexFromDayOfYear

- **Address:** `0x140279328`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint16_t Calendar_ZodiacIndexFromDayOfYear(uint16_t dayOfYear)`
- **Callers:** Recruit_GenerateUnit, Unit_ApplySpawnRecord, Party_EggUpkeep
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the zodiac sign index (0..11) of a day of the year by counting how many of twelve start-day thresholds the day has reached.

## Behavior

- V: walks the twelve 16-bit values that start at 0x14067E1B0 (the loop ends at the address 24 bytes on) and counts those that are at most the argument.
- V: returns (count + 9) modulo 12, so a day before the first threshold gives 9 and the sign index rotates as the thresholds are passed.
- V: the table is read only here (the comparison is at 0x140279334).

## Referenced by

- Reads tables: [CalendarZodiacStartDays](../tables/CalendarZodiacStartDays.md)

## Notes

Unit_ApplySpawnRecord turns a spawn entry's birthday into a day of the year (the DaysBeforeMonth table plus the day) and passes it here to get the zodiac nibble. The name is ours (the database label is sub_140279328).

## Open questions

? which sign each index stands for; the mapping was not decoded here.
