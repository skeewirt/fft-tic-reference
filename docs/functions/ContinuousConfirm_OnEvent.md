# ContinuousConfirm_OnEvent

- **Address:** `0x14015135C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnEvent(UIAddonFFTOBattleContinuous *addon, int event, ...)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Addon event handler of the continuous-battle screen.

## Behavior

- V: handles events 5, 6 and 0x13 (a switch on the event number; event 0x26 is a case of it).
- V: event 0x26 whose state name equals a kept +0x08 point state name plays UI sound cue 0xAA.
- ?: what event 0x26 is.

## Open questions

None recorded.
