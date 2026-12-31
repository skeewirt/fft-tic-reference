# LegacyListRowSlot

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x140692EF0`
- **Rows:** 48 rows of 1 byte
- **Keyed by:** treasure 0..47
- **Row layout:** [LegacyListRowSlotRow](../structs/LegacyListRowSlotRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which of the 48 treasures of the errands is a readable book: 1 to 5 the book, 0 none. The middle part of the 112-byte list of errand finds at 0x140692EC0. Verdict: engine-data.

## Behavior

- V: bytes 48 to 95 of the list at 0x140692EC0; 48 bytes before it the record block of each treasure (0x21..0x4D), 16 bytes after it that of each wonder (LegacyMenuRowIcons).
- V: MenuCtl_Entry27 (the old treasure list): a button on a treasure whose byte is 0 does nothing; otherwise byte - 1 is the book it opens.
- V (data): treasures 18, 19, 20, 21 and 32 are the five books; the event variables of the five books of the Chronicle are 818 to 821 and 832, 800 + the treasure.

## Notes

Our names, given before the use was known (it is no list row slot). Tags: V.

## Open questions

None recorded.
