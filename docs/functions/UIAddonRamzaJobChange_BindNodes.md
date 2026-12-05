# UIAddonRamzaJobChange_BindNodes

- **Address:** `0x14013BF8C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddonRamzaJobChange_BindNodes(void *addon)`
- **Callers:** (none direct: vtable 0x140710E28 slot 4)
- **Callees:** GUINode_FindDescendant, GUINode_FindPartByName, GUIWidget_FindFirstKind1Component2, UIName_Key, UIName_ReleaseKey, CharaRender_RegisterSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the layout nodes of the job change screen (vtable slot 4 of the addon).

## Behavior

- V: finds the nodes 'All' and 'UnitJobChange', then 'JobBefore' with its part 'Unit' (stored at addon +120; when slot +48 is in use CharaRender_RegisterSlot(+48, node)) and 'JobAfter' with its part 'Unit' (stored at +128; slot +80).

## State touched

- Calls: [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md)

## Referenced by

- Appears in flows: [InBattleJobChangeScreen](../flows/InBattleJobChangeScreen.md)

## Open questions

None recorded.
