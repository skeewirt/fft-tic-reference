# DeepDungeonList_DrawRow

- **Address:** `0x140161704`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 DeepDungeonList_DrawRow(void *screen, void *item, int index)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, sub_140161BA4, sub_140161EE8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one row of the deep-dungeon list: the row's name in the 'Title' part.

## Behavior

- V: row (key = the list item's value at +548) name (+0x4) is the format argument of text id 0x657 in the part 'Title'; then sub_140161BA4 and, for the focused row, sub_140161EE8.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Notes

Name is ours.

## Open questions

None recorded.
