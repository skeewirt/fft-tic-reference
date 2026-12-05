# AnnounceBanner_Show

- **Address:** `0x1401527C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AnnounceBanner_Show(void *widget, int key, void *args, int kind)`
- **Callers:** Announce_Raise
- **Callees:** GUITextNode_SetTextById, BattleMsg_TextFromDescriptor, GUITextNode_SetTextExpanded, sub_1401D1EAC, sub_1401D1E30

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills and shows the announcement banner for one UIAnnounce row.

## Behavior

- V: clears the text node (widget +48); the row's second typed reference (type word +0x14): type 27 -> GUITextNode_SetTextById(node, +0x18, args); type 171 -> BattleMsg_TextFromDescriptor({1, 171, 0, +0x18}) (C_Mes_Id_Sample, table 172) -> GUITextNode_SetTextExpanded.
- V: plays the 'timer' state on the first kind-1 component, shows the widget (sub_1401D1EAC / sub_1401D1E30), then plays 'Notification' (kind 10) or 'Error' (any other kind) on node +56.

## State touched

- Calls: [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [BattleMsg_TextFromDescriptor](BattleMsg_TextFromDescriptor.md), [GUITextNode_SetTextExpanded](GUITextNode_SetTextExpanded.md), [sub_1401D1EAC](sub_1401D1EAC.md), [sub_1401D1E30](sub_1401D1E30.md)

## Referenced by

- Called by: [Announce_Raise](Announce_Raise.md)
- Resolves registries: [TypedReferenceTypes](../registries/TypedReferenceTypes.md)

## Open questions

None recorded.
