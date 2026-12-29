# UIListGadget_SetCursor

- **Address:** `0x14028D8F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIListGadget_SetCursor(UIListGadget *gadget, int row, int scroll_row, int instant)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the cursor to a row and focuses the row.

## Behavior

- V: read from the decompilation.

## Referenced by

- Called by: [BgmMode_OnTabButton](BgmMode_OnTabButton.md), [JobChangeAddon_StepAbilityView](JobChangeAddon_StepAbilityView.md), [TavernErrands_OnStateChange](TavernErrands_OnStateChange.md), [UIListGadget_ClassicInput](UIListGadget_ClassicInput.md), [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md)

## Open questions

None recorded.
