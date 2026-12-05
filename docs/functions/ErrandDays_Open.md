# ErrandDays_Open

- **Address:** `0x1401A2A94`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandDays_Open(void *screen, ErrandBoardEntry *entry)`
- **Callers:** TavernMenu_OnCommand
- **Callees:** ErrandDays_Set, FormatArgs_Push

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the errand day picker for a board entry: copies the entry into the screen and shows its day period and the first day.

## Behavior

- V: copies the 0x158-byte board entry into the screen object at +0x858.
- V: calls ErrandDays_Set with the entry's days_base, then writes the entry's days_base (+0x150) and days upper bound (+0x154) as the format arguments of the two texts of the day period (the screen's text objects at a1 + 313 and a1 + 326).

## State touched

- Calls: [ErrandDays_Set](ErrandDays_Set.md), [FormatArgs_Push](FormatArgs_Push.md)

## Referenced by

- Appears in flows: [ErrandDayPickerFromBoardEntry](../flows/ErrandDayPickerFromBoardEntry.md)

## Notes

Proposed name; the sub_ names remain in the database. The 0x158 bytes are copied as two blocks of 128 bytes, five of 16 and one of 8 (vector moves), so the size is not an operand of the body.

## Open questions

None recorded.
