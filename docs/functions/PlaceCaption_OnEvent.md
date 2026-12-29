# PlaceCaption_OnEvent

- **Address:** `0x14013B21C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `double PlaceCaption_OnEvent(void **caption, void *a2, void *event)`
- **Callers:** the interface's events (through the table)
- **Callees:** UIAddon_OnEventBase, sub_1401D1EAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hides the scene's caption when its clock has run out.

## Behavior

- V: a function of UIAddonFFTOEventCaption's table (0x140711118); no direct call.
- V: event 39 (a state has ended) with the name caption hides the widget; everything goes through UIAddon_OnEventBase first.

## State touched

- Calls: [UIAddon_OnEventBase](UIAddon_OnEventBase.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Notes

Was sub_14013B21C.

## Open questions

None recorded.
