# ContinuousConfirm_Show

- **Address:** `0x14015087C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_Show(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousConfirm_OnReady
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the screen's opening state.

## Behavior

- V: title_text (+0x5C) non-zero -> state 'ShowTitle' and UI sound cue 256; else 'Show' and cue 171.

## Referenced by

- Called by: [ContinuousConfirm_OnReady](ContinuousConfirm_OnReady.md)

## Open questions

None recorded.
