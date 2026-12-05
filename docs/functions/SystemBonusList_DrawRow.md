# SystemBonusList_DrawRow

- **Address:** `0x140195ED0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SystemBonusList_DrawRow(void *screen, void *item, int index)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one row of the system bonus list: the title and the owned state.

## Behavior

- V: the row's text part gets the SystemBonusItem title (+0x4); the entry's owned byte (+4 of the list entry) picks text id 3702 or 3703 and a state.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [GUINode_PlayState](GUINode_PlayState.md)

## Notes

Name is ours.

## Open questions

None recorded.
