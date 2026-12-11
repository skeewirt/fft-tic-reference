# ConfigMenu_BuildResolutionList

- **Address:** `0x140193108`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_BuildResolutionList(UIAddonFFTOConfig *addon)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, GetSystemMetrics

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of resolutions the display settings row offers: the ConfigItemResolution rows whose Resolution fits the screen.

## Behavior

- V: starts from the desktop size (GetSystemMetrics, at least 1280 x 720), replaced by the size of the render device's chosen display when it is found.
- V: walks the ConfigItemResolution table (252); each row's +4 (resolution) is a key of Resolution (257); the Resolution row's width (+4) and height (+8) are compared with the screen size and the fitting ones are appended to the add-on's 24-byte resolution list at +3312.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. ConfigMenu_DrawRowValue prints the chosen entry as 'width x height'.

## Open questions

? the 24-byte entry layout.
