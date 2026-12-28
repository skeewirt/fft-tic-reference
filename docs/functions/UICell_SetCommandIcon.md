# UICell_SetCommandIcon

- **Address:** `0x14029AF64`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char UICell_SetCommandIcon(void *cell, void *icon, int number, void *name, const char *text, char always)`
- **Callers:** JobChangeAddon_FillAbilitySlot, UnitEquipPanel_FillSlot, AbilityCard_ShowCommand, sub_1402A3B0C
- **Callees:** JobCommandIcon_FormatPath, JobTreePanel_SetTextKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a job command's icon and name into a cell.

## Behavior

- V: the picture is JobCommandIcon_FormatPath(number), without the test JobCommand_FormatIconPath makes: 25 and 26, which that one draws as an ability icon, name a picture the game does not have.
- V: always = 0: with a number of 0 or less the icon and the name are hidden (+144). always = 1: the icon stays, the name goes with number 0.

## State touched

- Calls: [JobTreePanel_SetTextKey](JobTreePanel_SetTextKey.md)

## Referenced by

- Called by: [AbilityCard_ShowCommand](AbilityCard_ShowCommand.md), [JobChangeAddon_FillAbilitySlot](JobChangeAddon_FillAbilitySlot.md), [UnitEquipPanel_FillSlot](UnitEquipPanel_FillSlot.md)

## Notes

Name is ours (was sub_14029AF64).

## Open questions

None recorded.
