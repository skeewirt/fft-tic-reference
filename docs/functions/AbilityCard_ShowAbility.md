# AbilityCard_ShowAbility

- **Address:** `0x1402A102C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char AbilityCard_ShowAbility(void *card, void *row)`
- **Callers:** EquipAbilityList_ShowEntryDetail, JobChangeAddon_OnListEvent, StatusPanel_ShowSlotDetail, sub_140101888, sub_140101F7C, sub_1401282F8, sub_14013297C
- **Callees:** AbilityHelp_SetCostSpeedElement, Ability_GetAuxRecord, GUINode_PlayShowHide, GUINode_SetPosition, GUINode_SetSize, GUITextNode_UpdateLayout, JobTreePanel_FillTexts, sub_1400F5828, UICell_SetAbilityIcon, sub_14029F3F8, sub_1402A1DA0, sub_1402A26B4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the card that explains an ability: name, icon, text, MP cost, speed, elements, and how many pages it has.

## Behavior

- V: does nothing until the card's component (card +40) and its main text (+400) are resolved.
- V: from the row: ability +64, icon +68, +72, texts from +80, elements +172, MP cost +176, speed +180, the 'not known' byte +184. The card keeps the ability at +656, the cost at +660, +72 at +664 and +184 at +665.
- V: the number of pages (+356) is 2 when Ability_GetAuxRecord answers 6, 1 when it answers 7 or 8, 3 for every other kind; a page (+352) past the last goes back to 0.
- V: all three pages are laid out once to find the greatest height (at least 525), the background (+168) is given that height, then the present page is shown.

## State touched

- Calls: [AbilityHelp_SetCostSpeedElement](AbilityHelp_SetCostSpeedElement.md), [Ability_GetAuxRecord](Ability_GetAuxRecord.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_SetPosition](GUINode_SetPosition.md), [GUINode_SetSize](GUINode_SetSize.md), [GUITextNode_UpdateLayout](GUITextNode_UpdateLayout.md), [JobTreePanel_FillTexts](JobTreePanel_FillTexts.md), [UICell_SetAbilityIcon](UICell_SetAbilityIcon.md)

## Open questions

? the row's +72 (kept at card +664).
