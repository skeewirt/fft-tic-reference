# GuideList_DrawRow

- **Address:** `0x14017D3D4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char GuideList_DrawRow(void *screen, void *entry, unsigned index)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKeys, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one row of the guide list: the guide's name and its 'new' mark.

## Behavior

- V: the part 'TextName' is the heading (title, +0x14) of the guide's page 0 (the guide's guide_page, +0x10, page index 0); the node 'New' plays 'Hide' or 'Show' by the new mark.

## State touched

- Calls: [UITable_GetRowByKeys](UITable_GetRowByKeys.md), [GUINode_PlayState](GUINode_PlayState.md)

## Notes

Name is ours. A guide's own title column (+0x24) is not what the row shows.

## Open questions

None recorded.
