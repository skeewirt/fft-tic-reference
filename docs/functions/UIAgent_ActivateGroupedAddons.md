# UIAgent_ActivateGroupedAddons

- **Address:** `0x1401D18A8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAgent_ActivateGroupedAddons(UIAgent *agent)`
- **Callers:** UIAddon_ApplyRowToWidget
- **Callees:** sub_1401D1E30, UITable_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Activates the agent's add-ons that carry the 'grouped' row flag, all at once, unless one of them is still pending.

## Behavior

- V: first scans the agent's add-on list (+16..+24): when an add-on whose UIAddon row +0x1A is non-zero has its byte +41 still 0, it stops there and activates nothing.
- V: otherwise it activates (sub_1401D1E30) every add-on whose row +0x1A is non-zero.

## State touched

- Calls: [sub_1401D1E30](sub_1401D1E30.md), [UITable_GetRow](UITable_GetRow.md)

## Referenced by

- Called by: [UIAddon_ApplyRowToWidget](UIAddon_ApplyRowToWidget.md)
- Observed behaviours: [UIAddonRowFlagsAreReadByTheGuiCoreWalks](../behaviors/UIAddonRowFlagsAreReadByTheGuiCoreWalks.md)

## Notes

Name is ours. This pairs with UIAddon row +0x1A (unknown1a): add-ons that carry it are shown together.

## Open questions

None recorded.
