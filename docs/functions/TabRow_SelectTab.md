# TabRow_SelectTab

- **Address:** `0x1402A89C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TabRow_SelectTab(TabRowGadget *g, int index)`
- **Callers:** TabRow_SetSubTabs, TabRow_OnInput, GUIList_SetCount
- **Callees:** sub_1400F5828, GUITabButton_Select, GUITabButton_Deselect

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Selects one tab of the tab row (or none) and shows its title.

## Behavior

- V: runs only when sub_1400F5828 accepts the tab buttons (+184, count +928).
- V: index below 0 deselects every tab (GUITabButton_Deselect); otherwise GUITabButton_Select on tab index.
- V: when the 'Text00' text part (+248) exists and the index is 0..6, its text id (+248) is set to the slot's title text (gadget +24 + 24 x index) and its dirty byte (+316) set when it changed.
- V: the selected index is stored at +924.

## State touched

- Calls: [GUITabButton_Select](GUITabButton_Select.md), [GUITabButton_Deselect](GUITabButton_Deselect.md)
- Writes: [TabRowGadget](../structs/TabRowGadget.md)

## Referenced by

- Called by: [GUIList_SetCount](GUIList_SetCount.md), [TabRow_OnInput](TabRow_OnInput.md)

## Open questions

None recorded.
