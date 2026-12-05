# ObtainedPanelEntryResolution

- **Kind:** observed behaviour
- **Scope:** engine (Book and Collection tables)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ItemObtainedPanel_Fill](../functions/ItemObtainedPanel_Fill.md), [tbl_ObtainedBookIds](../globals/tbl_ObtainedBookIds.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the 'obtained' panel maps an id to a Book or Collection row.

## Behavior

- V: kind 2 uses the Collection row of the id directly.
- V: kind 1 uses a Book row (key = id - 17, text id 1980) when the id is in tbl_ObtainedBookIds (5 ids); otherwise a Collection row with the id remapped: id + 16 below 17, else id - 4 + 16.
- V: title = name / title (+0x14); text = description_formatted (+0x1C) when non-empty, else description (+0x18); icon = icon_2 (+0x28).

## Open questions

None recorded.
