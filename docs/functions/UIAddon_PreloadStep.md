# UIAddon_PreloadStep

- **Address:** `0x1401D1148`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddon_PreloadStep(UIAddonManager *mgr)`
- **Callers:** not followed
- **Callees:** UITable_GetRow, sub_1400F4E24, sub_1400F4F20, GUIWidget_Hide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues the layouts of every UIAddon row flagged for preloading, then waits for them, and steps the manager's add-ons.

## Behavior

- V: state dword +176: in state 1, once the registry is ready, it walks UIAddon rows 0..263 and for each row with +0x18 (preload) non-zero and a path that is neither empty nor '#' queues the layout (sub_1400F4E24) and sets state 2.
- V: in state 2 it sets state 3 when the preload queue is empty (sub_1400F4F20).
- V: the rest walks the manager's add-on list for show / hide / close requests.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md), [GUIWidget_Hide](GUIWidget_Hide.md)

## Referenced by

- Observed behaviours: [UIAddonRowFlagsAreCopiedToTheRootWidget](../behaviors/UIAddonRowFlagsAreCopiedToTheRootWidget.md)

## Notes

Name is ours. The loop bound 0x108 is the number of UIAddon rows.

## Open questions

None recorded.
