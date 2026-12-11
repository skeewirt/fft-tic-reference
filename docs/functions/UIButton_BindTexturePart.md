# UIButton_BindTexturePart

- **Address:** `0x1403DC7BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIButton_BindTexturePart(void *widget, int key, int slot)`
- **Callers:** GuideIcon_ToGlyph, sub_1400F69BC, SortieScreen_BindBoxes, sub_140146B6C, sub_1403DB420
- **Callees:** UITable_GetRow, GUIWidget_EnsureSlotGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the texture part of a UIButton row to a widget slot group.

## Behavior

- V: UITable_GetRow(322, key); reads only the row dword +4 (0x1403DC83F) as a name and builds the texture part path 'ui/platform/<platform>/textureparts/<name>_uitx' plus its texture-part alias, then calls GUIWidget_EnsureSlotGroup. The second string at +8 is never read.
- V: the platform folder comes from dword_141D3B9C4 (registry UiPlatformFolder).
- V: the callers: GuideIcon_ToGlyph (0x1400F681C), sub_1400F69BC, SortieScreen_BindBoxes (0x140145AC8), sub_140146B6C, sub_1403DB420.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md)

## Referenced by

- Resolves registries: [UiPlatformFolder](../registries/UiPlatformFolder.md)

## Open questions

None recorded.
