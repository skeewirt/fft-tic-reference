# EquipAbilityList_RefreshMarks

- **Address:** `0x1403369F8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipAbilityList_RefreshMarks(int32_t old_id, int32_t new_id)`
- **Callers:** PartyMenu_EquipAbilityWord
- **Callees:** sub_1400ED3E8, EquipAbilityList_FillEntry, sub_140128FFC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After an ability is set, refills the open ability list's entries whose id is the old or the new one, so their equipped marks follow.

## Behavior

- V: only for the card rows 5..9 (StatusScreen's cursor row through sub_1400ED3E8).
- V: the locked flag is 1 when the selected party unit has no second command (+62 is 0) and the row is below 7, else 0.
- V: for each of the 146 pair entries (word_142E93E42, 8 bytes apart, the id in the low 10 bits; end 0xFFFF) whose id is old_id or new_id, it fills the list row with EquipAbilityList_FillEntry and hands it to the list (sub_140128FFC on the addon's list +96).

## State touched

- Calls: [sub_1400ED3E8](sub_1400ED3E8.md), [EquipAbilityList_FillEntry](EquipAbilityList_FillEntry.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Read whole (2026-12-11).

## Open questions

None recorded.
