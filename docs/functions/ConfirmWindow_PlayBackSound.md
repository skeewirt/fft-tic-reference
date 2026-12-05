# ConfirmWindow_PlayBackSound

- **Address:** `0x14029D0D0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_PlayBackSound(UIGadgetFFTOConfirmWindow *w)`
- **Callers:** menu interface slot 1
- **Callees:** SeDefine_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Slot 1 of the confirm window's menu interface: plays the back sound.

## Behavior

- V: SeDefine_Play(window +412) when the value is above 0.

## Open questions

None recorded.
