# BattleCamera_Reset

- **Address:** `0x140304094`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleCamera_Reset(void)`
- **Callers:** BattleLoad_StepFresh, sub_14030476C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the battle camera its start values while a battle loads.

## Behavior

- V: the angles 302, 0xE00 and 0 (4096 a turn), the scale 4096 on three axes, the point looked at 0, 0, 0, the place of the picture 256, 160, 640; the tile cursor to 0, 0, 0.
- V: returns 1.

## Referenced by

- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md)

## Notes

The two angles are one dword in the code, 234881326 (0x0E00 and 302), and once more the number 3584.

## Open questions

None recorded.
