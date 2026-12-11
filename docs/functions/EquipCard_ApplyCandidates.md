# EquipCard_ApplyCandidates

- **Address:** `0x140334208`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *EquipCard_ApplyCandidates(void)`
- **Callers:** sub_1403342D0, sub_1403358FC
- **Callees:** Inventory_AddCount, Party_WriteBackAll, JobScreen_RefreshAfterChange

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the five items of g_EquipCandidates on the selected party unit (the Optimize Equipment result): the unit's five equipment words go back to the inventory and the candidates are taken from it.

## Behavior

- V: Inventory_AddCount(word, +1) for each of the selected unit's words +84..+92.
- V: then for each kind 0..4: when the menu record byte +375 is not 0xFF and the word differs from the candidate, +375 = 0xFF; the word = the candidate; Inventory_AddCount(candidate, -1).
- V: ends with Party_WriteBackAll and JobScreen_RefreshAfterChange.

## State touched

- Calls: [Inventory_AddCount](Inventory_AddCount.md), [Party_WriteBackAll](Party_WriteBackAll.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md)

## Notes

Was sub_140334208. Read in IDA (2026-12-11). Only the five words are touched. The candidates come from sub_1402875A4, which counts the inventory only (Inventory_AddCount(id, 0)).

## Open questions

? what the menu record byte +375 holds (the combat set worn, 0xFF none: CombatSet_Apply writes the set number there).
