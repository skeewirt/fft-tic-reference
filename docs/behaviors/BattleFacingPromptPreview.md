# BattleFacingPromptPreview

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [g_BattleState](../globals/g_BattleState.md), [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

While the facing prompt is up (`g_BattleState` 19), the acting unit's scene object turns with each pad press: its facing word +0x7C holds the facing being chosen (0 toward -y, 1024 -x, 2048 +y, 3072 +x; (word >> 10) & 3 is the battle record's facing code). The battle record's own facing byte +0x51 keeps the old facing until the prompt is confirmed.

## Behavior

- V: Seen live: 19 while the facing prompt is up.
- V: Seen live: the scene object's +0x7C changed with each facing press while the record's +0x51 stayed until A.

## Open questions

None recorded.
