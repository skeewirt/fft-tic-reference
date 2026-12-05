# InventoryScreen_ApplyTab

- **Address:** `0x1401AAC74`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void InventoryScreen_ApplyTab(InventoryScreen *screen, int count, bool keep_cursor)`
- **Callers:** sub_140338060
- **Callees:** GUIList_SetCount, TextSlot_Apply, sub_1402A5054

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Refreshes the Inventory screen's item list for the selected tab: the list's row count and the tab's help line.

## Behavior

- V: the list is the screen's +2424; a pending reset flag at +4496 is cleared first (sub_1402A5054 on the list). GUIList_SetCount(list, count, selected tab +3708, keep_cursor, 1).
- V: the help line's text id is the selected tab's slot value of the tab-row gadget (screen +0xAE0, so the selected slot's +12 is screen +0xAFC + 24 x tab; 0 when the tab index is above 6); that value is the tab's UISubTab row help_text (+0x8).
- V: it clears the help text object's string (screen +4904: string at +32), puts the id in its +96 and draws it with TextSlot_Apply(..., 1): seen live 2026-12-05, 'View all the shields in your possession.' / '... headwear ...' as the tab changes.
- V: when keep_cursor is set and the screen's state +6092 is 1, it becomes 2.

## State touched

- Calls: [GUIList_SetCount](GUIList_SetCount.md), [TextSlot_Apply](TextSlot_Apply.md)

## Notes

Name is ours (was sub_1401AAC74).

## Open questions

None recorded.
