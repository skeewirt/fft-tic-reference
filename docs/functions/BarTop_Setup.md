# BarTop_Setup

- **Address:** `0x14019F330`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void BarTop_Setup(UIAddonFFTOBarTop *self)`
- **Callers:** (virtual: UIAddonFFTOBarTop vtable 0x14070C998, entry 4)
- **Callees:** GUIWidget_FindFirstKind1Component2, UIName_Key, GUINode_FindDescendant, UIName_ReleaseKey, UserSituation_IsMet, FacilityTop_BindNodes, MenuButtonLeft_SetButtonEnabled, sub_1402AC8E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets up the tavern's top menu (rumors, errands): the errand row is open only when situation 3220 holds.

## Behavior

- V: finds the BarTop node of the addon's widget, asks UserSituation_IsMet(3220) and binds the facility top menu at +72 with FacilityTop_BindNodes: UIMenuButtonLeft row key 3 when it holds, else 7, and UITexturePath row 23 as the first background picture.
- V: when it does not hold it also greys button 1 of the left menu buttons (MenuButtonLeft_SetButtonEnabled(+192, 1, 0, 0)); then selects the first row (sub_1402AC8E8 with text 1840).

## State touched

- Calls: [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [UserSituation_IsMet](UserSituation_IsMet.md), [FacilityTop_BindNodes](FacilityTop_BindNodes.md), [MenuButtonLeft_SetButtonEnabled](MenuButtonLeft_SetButtonEnabled.md)

## Referenced by

- Observed behaviours: [TavernErrandsOpenAtSituationCounter450](../behaviors/TavernErrandsOpenAtSituationCounter450.md)

## Notes

Name is ours (was sub_14019F330). V: the 3 / 7 argument is the UIMenuButtonLeft row key that fills the left menu buttons (MenuButtonLeft_BindNodes -> MenuButtonLeft_SetRow); I: row 7 is the variant that shows the errand button as "???" (on screen before Chapter 2, owner), and the greyed button 1 is the errand row.

## Open questions

None recorded.
