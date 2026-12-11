# Achievement_PushTelemetryToPlatform

- **Address:** `0x1400DF8B8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Achievement_PushTelemetryToPlatform(void *manager, int telemetryKey, int value)`
- **Callers:** AchievementManager_SetProgress
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hands an achievement's id text and a value to the platform interface.

## Behavior

- V: fetches the TelemetryAchievement-en row of telemetryKey, reads its id_text string (+0x10, 0x1400DF985), sets the platform string slot 27 to it and the platform integer slot 26 to the value.
- V: called from AchievementManager_SetProgress with descriptor[1].

## Referenced by

- Called by: [AchievementManager_SetProgress](AchievementManager_SetProgress.md)

## Open questions

? what the platform slots 26 and 27 are.
