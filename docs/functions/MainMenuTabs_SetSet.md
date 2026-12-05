# MainMenuTabs_SetSet

- **Address:** `0x14013CA80`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MainMenuTabs_SetSet(void *menu, int set)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the tab header titles from a UIMenuTab set.

## Behavior

- V: the titles are the ui_text (+0x4) of up to 4 rows of the set; the layout states are 'TabAll' (one row) or 'TabSystem' (four rows).

## Open questions

None recorded.
