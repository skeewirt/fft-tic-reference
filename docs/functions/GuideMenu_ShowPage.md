# GuideMenu_ShowPage

- **Address:** `0x14017D144`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GuideMenu_ShowPage(GuideMenu *menu)`
- **Callers:** not followed
- **Callees:** GuideList_BuildCategory, GuideList_BuildLessons, UIListGadget_SetCount, UIListGadget_Show, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of the selected guide tab, sets its page title and plays 'ShowList' (or 'ShowNone' when the list is empty).

## Behavior

- V: the title text id is the GuideCategory row's +0x0C (title_text), read at 0x14017D393.
- V: builds the list with GuideList_BuildCategory or GuideList_BuildLessons by the screen's byte +3066, shows the list gadget and plays the matching state.

## State touched

- Calls: [GuideList_BuildCategory](GuideList_BuildCategory.md), [GuideList_BuildLessons](GuideList_BuildLessons.md), [UIListGadget_SetCount](UIListGadget_SetCount.md), [UIListGadget_Show](UIListGadget_Show.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours.

## Open questions

None recorded.
