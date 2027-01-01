# MenuEntry_UpdateCompleteMark

- **Address:** `0x140163968`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *MenuEntry_UpdateCompleteMark(void *menu, int entry)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the 'complete' flag of a chronicle-menu entry (part read: the Collection and one further case).

## Behavior

- V: case 5 (Collection): walks every Collection row; when one has a zero scene variable (event_var, +0xC) the entry's flag byte (the local at offset 10) is 0, else 1 (all obtained = complete).
- V: case 6 does the same over table 182, testing scene variables 864 + i with the mask 4.
- V: the State of the Realm's entry keeps the newest open period's number in the low byte of the word at manager +0x1E62 and sets bit 8 when that number is new.
- V: the errands' loop ends at the row count of table 182, as in MenuEntry_IsOffered; the first errand without bit 0x04 leaves the mark off.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [SceneVar_Read](SceneVar_Read.md)

## Notes

Only the two cases above were read; the other cases were not followed. The name is ours.

## Open questions

? the other cases of the switch and the caller.
