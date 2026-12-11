# AchievementManager_SetProgress

- **Address:** `0x1400DF298`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementManager_SetProgress(void *manager, int achievementKey, int value)`
- **Callers:** AchievementManager_MergeTelemetryState
- **Callees:** Achievement_PushTelemetryToPlatform

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Records a progress value for an achievement and pushes the achievement to the platform.

## Behavior

- V: writes the value into the per-achievement byte array at manager +3393 (index = achievement key, only keys 1..49, tested as key - 1 below 0x32), clamps it by a record found through sub_1400DF774, calls sub_1400DF8B8 (Achievement_PushTelemetryToPlatform) with descriptor[1], and updates the achieved bytes at manager +3343 / +3344.
- V: of the records it finds through sub_1400DF774 it reads only fields 0, 1 and 4; it does not read the telemetry descriptor's later fields.

## State touched

- Calls: [Achievement_PushTelemetryToPlatform](Achievement_PushTelemetryToPlatform.md)
- Writes: [g_GameAchievementManager](../globals/g_GameAchievementManager.md)

## Referenced by

- Called by: [AchievementManager_MergeTelemetryState](AchievementManager_MergeTelemetryState.md)

## Open questions

None recorded.
