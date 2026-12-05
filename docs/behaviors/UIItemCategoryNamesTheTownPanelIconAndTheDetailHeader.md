# UIItemCategoryNamesTheTownPanelIconAndTheDetailHeader

- **Kind:** observed behaviour
- **Scope:** engine (item categories)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMapLocationPanel_Init](../functions/WorldMapLocationPanel_Init.md), [EquipDetail_Refresh](../functions/EquipDetail_Refresh.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UIItemCategory table (38) has two readers: the town information panel binds each category's symbol node from town_icon_node, and the equipment detail panel takes the category name for its header.

## Behavior

- V: WorldMapLocationPanel_Init fetches row c for each category, formats the node name IconEquipCategory%02d with row +0x14 (town_icon_node), finds that node of the panel and its part 'Icon' and binds the category's symbol to it; -1 names no node.
- V: EquipDetail_Refresh takes the name string (+0x4) of the category of the item's UI text row (+0x24) as the header text and puts category + 1 into the header symbol node's part number (+0xF8).
- V: +0x0, +0x8, +0xC (0x01000000 on every row), +0x10, +0x18 (0..3) and +0x1C are read by neither.

## Open questions

None recorded.
