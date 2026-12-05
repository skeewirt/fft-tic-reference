# SystemBonus_Grant

- **Address:** `0x1401004B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 SystemBonus_Grant(void *state, int bonus)`
- **Callers:** not recorded
- **Callees:** NxdTable_GetSetEntries, Inventory_AddWithOverflow, sub_1400FF6B8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the contents of a system bonus to the player once.

## Behavior

- V: once per bonus (the state byte at +17 + 2 x bonus): for each content of the bonus's set: an item link adds the item (Inventory_AddWithOverflow, quantity 1); a special-item link adds its item with the special item's quantity (+0x10), or, when its own link is table 120, sets the situation flag (+0xC).

## State touched

- Calls: [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [Inventory_AddWithOverflow](Inventory_AddWithOverflow.md)
- Reads: [g_SystemBonusSpecialItemTable](../globals/g_SystemBonusSpecialItemTable.md), [g_SystemBonusItemContentsTable](../globals/g_SystemBonusItemContentsTable.md)

## Referenced by

- Observed behaviours: [SystemBonusRefreshAndGrant](../behaviors/SystemBonusRefreshAndGrant.md)

## Notes

Name is ours.

## Open questions

None recorded.
