# ContinuousConfirm_Construct

- **Address:** `0x14014EEA4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_Construct(UIAddonFFTOBattleContinuous *addon)`
- **Callers:** ContinuousBattle_Begin
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of the 1040-byte continuous-battle confirm addon.

## Behavior

- V: sets up the member layout listed in the structure ContinuousConfirmAddon (nodes, button layout count, marker state, the kept row entry at +976).

## Referenced by

- Called by: [ContinuousBattle_Begin](ContinuousBattle_Begin.md)

## Open questions

None recorded.
