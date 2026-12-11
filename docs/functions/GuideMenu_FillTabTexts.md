# GuideMenu_FillTabTexts

- **Address:** `0x14017BB30`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GuideMenu_FillTabTexts(GuideMenu *menu)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the tab buttons' texts of the guide screen from the GuideCategory rows.

## Behavior

- V: walks GuideCategory (301) entries by index (starting at 1, or 7 when the screen's byte +3066 is 0) up to 3 or 6 tabs; each entry's +8 (tab_text, read at 0x14017BC34) becomes the tab button's text id.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. GuideCategory +0 and the +4 string are never read.

## Open questions

None recorded.
