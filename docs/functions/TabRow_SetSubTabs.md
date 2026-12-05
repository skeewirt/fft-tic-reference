# TabRow_SetSubTabs

- **Address:** `0x1402A876C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TabRow_SetSubTabs(TabRowGadget *gadget, int set, int reset)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the tab-row gadget from a UISubTab set.

## Behavior

- V: the count (at most 7) of the set's rows -> +928; slot i (24 bytes from +16: TabButton node, +24 title text = ui_text (+0x4), +28 = row +0x8, +32 Collision00 part); 'Icon' +248 = the row's icon_part byte (+0xC); the states 'Tab%02d' by count; the refresh shows slot[+924]'s +24 text in 'Text00' (+248 node).
- V: the slot field +28 (row +0x8, help lines 1311..1318 on the inventory sets) has no reader found.

## State touched

- Writes: [SubTabSlot](../structs/SubTabSlot.md)

## Referenced by

- Called by: [TabRow_BindNodes](TabRow_BindNodes.md)

## Notes

TabRow_SelectTab selects a tab, TabRow_OnInput is the input (actions 39 / 40 = previous / next), TabRow_BindNodes binds. Structure: TabRowGadget.

## Open questions

None recorded.
