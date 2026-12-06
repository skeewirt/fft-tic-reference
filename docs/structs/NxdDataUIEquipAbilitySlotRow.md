# NxdDataUIEquipAbilitySlotRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_equip_ability_slot table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_sub_tab"></a>`0x4` | ui_sub_tab | `int32` | V | Read in the code: UISubTab (table 61) key of the tabs the slot's item or ability list shows: sub_1402A62E4 passes it to the tab builder sub_1402A876C and shows the tab arrows when UISubTab has more than one row for it; 0 = no tabs. Observed in the stock rows: 0 to 8, 9 distinct values. |
| <a id="icon"></a>`0x8` | icon | `int32` | V | Read in the code: Symbol part number of the slot (written into the symbol node's +0xF8 by JobChangeAddon_OpenAbilityTab, sub_140294A44, sub_140295558, sub_14029643C and sub_1402A4868). Observed in the stock rows: 0 to 10, 11 distinct values. |
| <a id="ui_sub_tab_2"></a>`0xC` | ui_sub_tab_2 | `int32` | V | Read in the code: A second UISubTab key for the slot (24..27 on the hand, head, body and accessory slots, 0 elsewhere): sub_140197BCC rebuilds the open list's tabs from it on its notification 6 (through sub_1402A5E38). Observed in the stock rows: 0 to 27, 5 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIEquipAbilitySlot](../tables/NxdDataUIEquipAbilitySlot.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
