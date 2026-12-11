# ConfigMenu_SelectCategory

- **Address:** `0x1401B708C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_SelectCategory(UIAddonFFTOConfig *addon, int category)`
- **Callers:** not followed
- **Callees:** ConfigMenu_FillCategoryRows

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches the settings screen to a category and rebuilds its row list.

## Behavior

- V: when the category (addon +1496) changes, stops the states 'ShowConfig' and 'ShowConfirm' and plays the other one; category 15 is the confirm page.
- V: stores the category at addon +1496, then calls ConfigMenu_FillCategoryRows (the call at 0x1401B718E).

## State touched

- Calls: [ConfigMenu_FillCategoryRows](ConfigMenu_FillCategoryRows.md)

## Notes

Name is ours.

## Open questions

None recorded.
