# TitlePlaymode_ShowBirthSign

- **Address:** `0x1401C6720`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char TitlePlaymode_ShowBirthSign(void *addon)`
- **Callers:** sub_1401C5AB4, sub_1401C5B88, sub_1401C6A98
- **Callees:** sub_1402CD168, sub_1400FC064, GUIWidget_EnsureSlotGroup, UIName_Key, UIName_Assign, UIName_ReleaseKey, sub_1400FE9D0, GUITextNode_SetTextById, __security_check_cookie

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the star sign and its day for the birthday chosen at a new game.

## Behavior

- V: takes the month and the day at addon + 940 and + 944 through sub_1402CD168.
- V: the sign's picture (sub_1400FC064, sign - 1) goes to the part at + 336, its name (UI text 2248 + (sign + 1) % 12) to + 344, the day of the sign (UI text 2240 with one number) to + 352.

## State touched

- Calls: [sub_1402CD168](sub_1402CD168.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md), [UIName_Key](UIName_Key.md), [UIName_Assign](UIName_Assign.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUITextNode_SetTextById](GUITextNode_SetTextById.md)

## Notes

Name is ours.

## Open questions

None recorded.
