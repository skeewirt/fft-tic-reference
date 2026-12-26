# BattleUnitNames_WriteList

- **Address:** `0x140226C2C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleUnitNames_WriteList(void)`
- **Callers:** sub_140234A94, Battle_SaveCapture, sub_1402CE5C8, sub_1402CE7A8, sub_1402FC484
- **Callees:** sub_140242AA8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the names of the battle's 21 units one behind the other into the text list that messages take a unit's name from.

## Behavior

- V: the list starts at the pointer 0x140D409D0, text list 8 of g_TextPoolTable.
- V: for each of the 21 records: a name of at most 16 bytes is copied from +0x14C up to and with its end byte (0xFE or 0xFF); a name of 16 bytes without an end byte gets 0xFE behind it, so a unit takes 17 bytes at most.
- V: an empty record (+1 is 0xFF) gives the end byte 0xFE alone, so the n-th name is always the n-th unit's.
- V: calls sub_140242AA8 first.

## State touched

- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md), [g_TextPoolTable](../globals/g_TextPoolTable.md)

## Referenced by

- Observed behaviours: [AUnitsNameIsReadToItsEndByte](../behaviors/AUnitsNameIsReadToItsEndByte.md)

## Notes

Source: exe code read 2026-12-26. 117 bytes, read whole.

## Open questions

? how long the memory behind the list's pointer is.
