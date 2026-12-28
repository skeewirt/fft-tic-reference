# UICell_SetAbilityIcon

- **Address:** `0x14029AE60`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 UICell_SetAbilityIcon(void *cell, void *icon, int number, void *name, const char *text, char empty)`
- **Callers:** JobChangeAddon_FillAbilitySlot, UnitEquipPanel_FillSlot, AbilityCard_ShowAbility, sub_1401287A0, sub_1402A3B0C
- **Callees:** AbilityIcon_FormatPath, JobTreePanel_SetTextKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws an ability's icon and name into a cell.

## Behavior

- V: the picture is AbilityIcon_FormatPath(number); empty = 1: picture 51 and UI text 712 as the name.
- V: a number of 0 or less with empty = 0 hides both (+144).

## State touched

- Calls: [AbilityIcon_FormatPath](AbilityIcon_FormatPath.md), [JobTreePanel_SetTextKey](JobTreePanel_SetTextKey.md)

## Referenced by

- Called by: [AbilityCard_ShowAbility](AbilityCard_ShowAbility.md), [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md), [UnitEquipPanel_FillSlot](UnitEquipPanel_FillSlot.md)

## Notes

Name is ours (was sub_14029AE60).

## Open questions

None recorded.
