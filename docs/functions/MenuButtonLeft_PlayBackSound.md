# MenuButtonLeft_PlayBackSound

- **Address:** `0x1402ABF90`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_PlayBackSound(void *menu_if)`
- **Callers:** vtable 0x140716978 slot 1
- **Callees:** sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Slot 1 of the left menu buttons' menu interface (vtable 0x140716978 at gadget +16): plays the back sound.

## Behavior

- V: SeDefine key 15 (sub_1400F4BCC).

## State touched

- Calls: [sub_1400F4BCC](sub_1400F4BCC.md)

## Open questions

None recorded.
