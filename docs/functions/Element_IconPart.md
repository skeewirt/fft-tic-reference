# Element_IconPart

- **Address:** `0x1400FB810`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int Element_IconPart(int element_mask)`
- **Callers:** EquipDetail_Refresh (element image, 'ShowElement'), AbilityHelp_SetCostSpeedElement (ability help)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the icon part number of the highest element in an element mask.

## Behavior

- V: the argument is one byte; its highest set bit selects the UIElementAttribute row key (bit 7, tested as the sign of the byte, -> 8 Fire; 0x40 -> 7 Lightning, 0x20 -> 6 Ice, 0x10 -> 5 Wind, 0x08 -> 4 Earth, 0x04 -> 3 Water, 0x02 -> 2 Holy, 0x01 -> 1 Dark; no bit -> 0); the result is the row's icon_part byte (+0x8). The table is read through the cache qword_143CDA3E0.

## State touched

- Reads: [g_UIElementAttributeTable](../globals/g_UIElementAttributeTable.md)

## Referenced by

- Called by: [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md)
- Observed behaviours: [EquipDetailCategoryFilter](../behaviors/EquipDetailCategoryFilter.md)
- Resolves registries: [ElementMaskBits](../registries/ElementMaskBits.md)

## Open questions

None recorded.
