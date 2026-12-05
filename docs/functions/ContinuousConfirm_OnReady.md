# ContinuousConfirm_OnReady

- **Address:** `0x14014DBF4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_OnReady(ContinuousScreen *screen, int event)`
- **Callers:** not recorded
- **Callees:** ContinuousConfirm_Setup, ContinuousConfirm_Show, sub_14014EBC8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Screen step for the addon event 65537 (layout ready) of the continuous-battle screen.

## Behavior

- V: calls ContinuousConfirm_Setup; the first time (screen state 1) it also calls ContinuousConfirm_Show and sub_14014EBC8 (which starts the BGM transition named by row +0x58, column bgm_transition; the offset is read in that callee) and sets state 2.
- ?: the meaning of the state numbers.

## State touched

- Calls: [ContinuousConfirm_Setup](ContinuousConfirm_Setup.md), [ContinuousConfirm_Show](ContinuousConfirm_Show.md)

## Referenced by

- Appears in flows: [ContinuousBattleConfirmScreen](../flows/ContinuousBattleConfirmScreen.md)

## Open questions

None recorded.
