# EquipDetailCategoryFilter

- **Kind:** observed behaviour
- **Scope:** engine (UIStatusEffectCategory, UIElementAttribute)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [EquipDetail_BuildCategoryLines](../functions/EquipDetail_BuildCategoryLines.md), [StatusLists_BuildOrder](../functions/StatusLists_BuildOrder.md), [Element_IconPart](../functions/Element_IconPart.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the help page builders filter the status and element lines by category group.

## Behavior

- V: the request record's +52 is a group filter (-1 = none) and byte +56 = 1 excludes that group, 0 keeps only that group; it is compared with UIStatusEffectCategory category_group (+0x10).
- V: callers: the item help pages (+52 = 2, +56 = 1 on page 1, 0 on page 2), the ability help (the same) and one builder with +52 = -1.
- V: the element names are emitted in the order of the UIElementAttribute sort_order; the element bit tested is the entry's index in the table.

## Open questions

None recorded.
