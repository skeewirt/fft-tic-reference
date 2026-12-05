# GuideButtonVariantBytes

- **Kind:** observed behaviour
- **Scope:** engine (UIButtonGuide table 33)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GuideBar_LayoutRow](../functions/GuideBar_LayoutRow.md), [GuideIcon_ToGlyph](../functions/GuideIcon_ToGlyph.md), [sub_14013DD70](../functions/sub_14013DD70.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The two UIButtonGuide bytes that change how a guide-bar button is drawn.

## Behavior

- V: hold_gauge (+0x24): the third argument of sub_14013DD70, the hold-gauge switch of a guide slot ('Gauge_on' / 'Gauge_off', gauge node visible, slot +316).
- V: GuideIcon_ToGlyph takes +0x24 (first button) or +0x26 (second button) as the variant byte; non-zero gives no glyph for icons 3..12, 14, 20 and 21.

## Open questions

None recorded.
