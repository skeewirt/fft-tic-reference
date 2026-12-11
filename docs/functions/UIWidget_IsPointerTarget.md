# UIWidget_IsPointerTarget

- **Address:** `0x1401D21EC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool UIWidget_IsPointerTarget(GUIWidget *widget)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a widget is the one the pointer input reaches: shown, pointer input on, and no input barrier in front of it.

## Behavior

- V: false when the widget is null, not shown (+74) or has pointer input off (+77, set from UIAddon pointer_input); then walks the GUI core's widget list (core +24..+32) from the front: true when it reaches the widget, false when a widget before it blocks the widgets behind (+78).

## Notes

Name is ours (IDB: sub_1401D21EC).

## Open questions

None recorded.
