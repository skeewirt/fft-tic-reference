# TavernRumours_FillRow

- **Address:** `0x14019FE2C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char TavernRumours_FillRow(void *table, void *row, int index)`
- **Callers:** the list gadget (through the table)
- **Callees:** GUINode_FindPartByName, GUINode_FindState, GUINode_PlayState, GUINode_StopState, GUITextNode_SetTextById, UIName_Key, UIName_ReleaseKey, UITable_GetRowByKey, sub_14002620C, sub_14019E35C, sub_1400FE9D0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one row of the tavern's rumour list: the new mark, the title, the look of a row with something to take.

## Behavior

- V: slot 7 (+56) of the page's second table 0x14070C7C8; `table` is the page +48; no direct call.
- V: the entries lie from table +952 to +960, 16 bytes each: the rumour's number, two words, the read byte +12, a byte +13. An index outside does nothing.
- V: the new mark is hidden or shown by byte +12 (sub_14019E35C); the title of the nxd.Gossip row is an argument of the text (row at table +936) of the text node the page names (its slot 29: TextName).
- V: the row's state Quest plays when words +4 and +8 and byte +13 are not 0, else Default; the other of the two is stopped.

## State touched

- Calls: [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md), [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [sub_14002620C](sub_14002620C.md)

## Notes

Was sub_14019FE2C.

## Open questions

None recorded.
