# SaveSlotChapterLine

- **Kind:** observed behaviour
- **Scope:** engine (Chapter table, save list)
- **Area:** [Save data](../areas/save-data.md)
- **Affects:** [SaveLoadList_FillItem](../functions/SaveLoadList_FillItem.md), [SaveListSlotEntry](../structs/SaveListSlotEntry.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The chapter line of a save slot shows the title of the last Chapter row whose game_progress is not above the slot's main progress.

## Behavior

- V: SaveLoadList_FillItem walks Chapter rows by index 0..6, stops at the first row whose game_progress (+0x8) is greater than the entry's main_progress and shows the title (+0xC) of the last row passed; an empty string when the first row already stops.
- V: it is the only reader of the Chapter table.

## Open questions

None recorded.
