# ConfigMenu_StoreRowValue

- **Address:** `0x1401B838C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_StoreRowValue(UIAddonFFTOConfig *addon, int item, int value)`
- **Callers:** the settings screen's input and event code (not followed)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores a new value for a settings row and tells the add-on.

## Behavior

- V: for items 4 and 5 it first maps the chosen option index to the option row's value (+4) of the language option table.
- V: writes the value into the add-on's value array at +1248 + 4 * item, updates the value (+4) of the row's list entry, then calls the add-on's virtual slot 6 with (2, item id, value).

## Notes

Name is ours. The add-on slot 6 is the agent's event sink (UIAgentFFTOSystem_OnAddonEvent).

## Open questions

? which events reach it.
