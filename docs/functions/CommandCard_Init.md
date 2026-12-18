# CommandCard_Init

- **Address:** `0x140127960`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *CommandCard_Init(void *card)`
- **Callers:** sub_14022CBE4, EventMenu_NodeListTask
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears a command help card before it is filled: sixteen 88-byte display rows, the name part, the job part and the trailing fields.

## Behavior

- V: clears 16 rows of 88 bytes from card + 0 (each with its word +80 set to 1), the 72-byte name part at +1408 and the job part at +1488.
- V: sets the dwords +1556, +1568 and +1572 to -1 and +1552, +1560 and the byte +1580 to 0; returns the card.

## Referenced by

- Called by: [EquipAbilityList_ShowEntryDetail](EquipAbilityList_ShowEntryDetail.md)

## Notes

Name is ours (was sub_140127960).

## Open questions

None recorded.
