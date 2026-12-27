# TavernMenu_BuildItems

- **Address:** `0x1402D4C60`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void TavernMenu_BuildItems(int *menu)`
- **Callers:** sub_1402D4A3C
- **Callees:** EventVar_Read, WinRec_SetRect, WinRec_PutText, WinRec_CopyToVram

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the item list and the window of the old tavern menu.

## Behavior

- V: the list (dwords from menu +52, count at +48) starts with one item; event variable 145 not 0 adds item 1.
- V: item 2 (a report) is added when an errand under way has flag bit 0x04 and its town byte (g_ErrandActive entry +4) is the party's place (0x140D493E8), or that place is -1.
- V: item 3 is added when an errand under way has no such flag, item 4 always; texts are 47104 + item, for items 5 and 6 47376 and 47377.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [WinRec_SetRect](WinRec_SetRect.md), [WinRec_PutText](WinRec_PutText.md), [WinRec_CopyToVram](WinRec_CopyToVram.md)

## Referenced by

- Called by: [Tavern_Open](Tavern_Open.md)
- Observed behaviours: [ErrandTownIsAByte](../behaviors/ErrandTownIsAByte.md)

## Open questions

None recorded.
