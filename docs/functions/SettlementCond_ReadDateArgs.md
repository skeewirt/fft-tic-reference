# SettlementCond_ReadDateArgs

- **Address:** `0x1403442D8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_ReadDateArgs(int *month, int *day, int *today_month, int *today_day)`
- **Callers:** SettlementCond_DateAtLeast, SettlementCond_DateAtMost
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the (month, day) argument words of a settlement date test and today's month and day.

## Behavior

- V: stores the two words at word_140D493B8 into *month and *day, advances the index by 2, then *today_month = EventVar_Read(46) and *today_day = EventVar_Read(47).

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Referenced by

- Called by: [SettlementCond_DateAtLeast](SettlementCond_DateAtLeast.md), [SettlementCond_DateAtMost](SettlementCond_DateAtMost.md)

## Notes

Name is ours (was sub_1403442D8).

## Open questions

None recorded.
