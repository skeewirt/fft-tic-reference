# EquipAbilityList_ShowEntryDetail

- **Address:** `0x14033564C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipAbilityList_ShowEntryDetail(uint8_t *addon, int32_t entry)`
- **Callers:** sub_1403358FC
- **Callees:** sub_1400ED3E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the ability card of the ability list's entry under the list cursor.

## Behavior

- V: only for the card rows 5..9 (row 7 and later, or with a second command set); builds the card of the pair entry (word_142E93E42[4 * entry] & 0x3FF, job from g_JobAbilityPairList) into the list window's command card.

## State touched

- Calls: [sub_1400ED3E8](sub_1400ED3E8.md)

## Notes

Read 2026-12-11.

## Open questions

None recorded.
