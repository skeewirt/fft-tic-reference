# EquipDetail_BuildCategoryLines

- **Address:** `0x1400F94DC`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void EquipDetail_BuildCategoryLines(..., const uint8_t *attrRecord)`
- **Callers:** the equipment detail screens
- **Callees:** StatusLists_BuildOrder, AbilityTable_GetRow, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, UITable_GetRowByKey, sub_1400FA2C4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the text of the equipment detail category lines (UIStatusEffectCategory, nxd 56) for the equipment attribute record in the third argument.

## Behavior

- V: walks the category order list built by StatusLists_BuildOrder, gets each category row and switches on the category key.
- V: key 1 (Permanent): starts from the record's status set at +24 (5 bytes) and removes every status whose UIStatusEffect row +8 (column ui_status_effect_category) is not 1.
- V: key 2 lists the ability names of the record's bytes +44 and +45 (AbilityTable_GetRow).
- V: key 3 (Applies): starts from the 5 bytes at +9..+13 and adds the statuses of the set at +24 whose UIStatusEffect row +8 is 3.
- V: keys 8, 10 and 11 use record bytes +32, +31 and +30; key 9 uses +19..+23; key 13 reads two item ids at +36 and +40 through UITable 0x2D and their UIStatusEffect rows (sorted by row word +0x20).
- V: status names are drawn with sub_1400FA2C4 from the UIStatusEffect name string.
- V: while building the ordered status lines it skips a status whose UIStatusEffect byte +0x22 (column hidden_in_equipment_detail) is non-zero.
- V (2026-12-03): the attribute record's +52 is a group filter (-1 = none) and byte +56 = 1 excludes that group, 0 keeps only that group, compared with UIStatusEffectCategory category_group (+0x10) (lines 206..213). The callers set +52 = 2 with +56 = 1 on page 1 and 0 on page 2 (item and ability help) or +52 = -1; the element names are emitted in the UIElementAttribute order list, the element bit tested being the entry's index in the table.

## State touched

- Calls: [StatusLists_BuildOrder](StatusLists_BuildOrder.md), [AbilityTable_GetRow](AbilityTable_GetRow.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [ItemHelp_BuildPageText](ItemHelp_BuildPageText.md), [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md)
- Observed behaviours: [EquipDetailCategoryFilter](../behaviors/EquipDetailCategoryFilter.md)

## Open questions

? the other category keys' record fields.
