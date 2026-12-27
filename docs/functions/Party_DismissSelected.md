# Party_DismissSelected

- **Address:** `0x140284830`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Party_DismissSelected(void)`
- **Callers:** JobChange_PreviewScreenStep
- **Callees:** Party_SetSlotItem, sub_14011BA58

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Dismisses the selected party unit (the Status screen's Dismiss, after its confirm): its five items go back to the inventory, its save record is emptied and the roster order is renumbered.

## Behavior

- V: only when the menu record byte +114 (the character byte) is not 1..3 and the save index (word +44) is below 50.
- V: it does not test whether the unit is away on an errand.
- V: Party_SetSlotItem(unit, kind, 0) for kinds 0..4 (each item back to the inventory).
- V: the save record's byte +1 (g_UnitSaveData + 600 * index + 1) = 0xFF.
- V: then the roster order byte +290 of every record still in use is renumbered 0, 1, 2 ... from the lowest old value (54 records).
- V: ends with sub_14011BA58 on the Status screen's list object +64 child when its vtable +16 answers.

## State touched

- Calls: [Party_SetSlotItem](Party_SetSlotItem.md)

## Referenced by

- Observed behaviours: [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md)

## Notes

Was sub_140284830. Read in IDA (2026-12-11); the write of +1 caught live with a write watch on a dismissed unit (rip 0x1402848B2), after the notice page closed.

## Open questions

? whether the Dismiss confirm can be opened for a unit that is away on an errand.
