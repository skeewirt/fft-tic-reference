# BattleMenuStepRecord

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 32 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One battle command menu step.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="menu_id"></a>`0x0` | menu_id | `int16` | V | current menu id |
| <a id="screen_code"></a>`0x2` | screen_code | `uint16` | V | written to the window record +28 |
| <a id="window"></a>`0x4` | window | `int16` | V | window record index (88-byte records of g_BattleMenuBlock) |
| <a id="aux"></a>`0x6` | aux | `int16` | V | copied to word_140782B2C |
| <a id="window_flag"></a>`0x8` | window_flag | `int16` | V | written to the window record +32 |
| <a id="task"></a>`0x10` | task | `pointer` | V | task function, started in scene task slot 8 |
| <a id="alternate"></a>`0x18` | alternate | `int16` | V | step taken while bits 0x18000 of dword_140782A24 are set |

## Referenced by

- Described by tables: [BattleMenuSteps](../tables/BattleMenuSteps.md)

## Open questions

None recorded.
