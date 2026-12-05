# StatusScreen_BuildSkinList

- **Address:** `0x140125F38`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_BuildSkinList(void *screen)`
- **Callers:** sub_140114ECC, sub_140123170
- **Callees:** CharaColorSkin_Resolve, UITable_GetRowByKeys, UserSituation_IsMet, sub_14012713C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of palette skins the status screen offers for the shown unit and sends the footer event for the screen mode.

## Behavior

- V: v3 = CharaColorSkin_Resolve(screen +7268) (clamped 0..4); for n = 0..3 the list word +8704 + 2n = -1; when UITable_GetRowByKeys(276, screen +7268, n) exists and screen +7348 == 0 and the row's user_situation (+8) is 0 or met (UserSituation_IsMet), the next list word = n, and the entry equal to v3 sets screen +8712 (the current index).
- V: then sends a footer / help event (vtable +48 with ids 1006 / 1022 / 1007 / 1008 / 1050 / 1051 / 2024 / 2035) chosen by the screen mode (+7348) and the unit kind (+7264).
- V: screen +7264.. is the unit summary built by sub_1402C1628 and copied by StatusScreen_SetSummary; +7268 is the Chara row's chara_color_skin.

## State touched

- Calls: [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [UITable_GetRowByKeys](UITable_GetRowByKeys.md), [UserSituation_IsMet](UserSituation_IsMet.md)

## Referenced by

- Appears in flows: [CharacterSkinToPalette](../flows/CharacterSkinToPalette.md)
- Observed behaviours: [CharacterSkinChoiceOnTheStatusScreen](../behaviors/CharacterSkinChoiceOnTheStatusScreen.md)

## Notes

See the behaviour CharacterSkinChoiceOnTheStatusScreen.

## Open questions

None recorded.
