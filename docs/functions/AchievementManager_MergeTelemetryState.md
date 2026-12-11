# AchievementManager_MergeTelemetryState

- **Address:** `0x1400DF4A0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementManager_MergeTelemetryState(void *manager, const uint8_t *saveBlock)`
- **Callers:** not recorded
- **Callees:** AchievementManager_SetProgress

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a 172-byte achievement save block into the manager and fires the achievements the platform already reports as earned.

## Behavior

- V: copies a2 +0..+167 to manager +3344..+3511 and the dword at a2 +168 to manager +3512.
- V: walks the 24-byte descriptors at manager +32; for each reads descriptor[0] (achievement key) and descriptor[1] (telemetry key), fetches the TelemetryAchievement-en row (173) and reads its +0x0C (0x1400DF5FC).
- V: a platform object (qword_143CD9CB8 + 426344) is asked through its vtable +72 with that value; when it returns non-zero the function calls sub_1400DF298 (AchievementManager_SetProgress) for the descriptor and, if anything fired, sends an UnlockedNotification (vtable 0x140704078).
- V: this is the only reader of TelemetryAchievement-en +0x0C.
- V: the platform query is the object at [Application +0x68168], vtable slot +0x48 (0x1400DF62C), asked only when Application dword +0x681C0 is 1 and byte +0x681B0 is non-zero; the same platform call exists at 0x1400ABFC8. A true answer calls AchievementManager_SetProgress (0x1400DF63C) and sends the UnlockedNotification (0x1400DF658).

## State touched

- Calls: [AchievementManager_SetProgress](AchievementManager_SetProgress.md)
- Reads: [g_TelemetryAchievementTable](../globals/g_TelemetryAchievementTable.md)
- Writes: [g_GameAchievementManager](../globals/g_GameAchievementManager.md)

## Referenced by

- Observed behaviours: [TelemetryAccessorsFeedTheEngineTelemetryDatabase](../behaviors/TelemetryAccessorsFeedTheEngineTelemetryDatabase.md)

## Open questions

? what the number at telemetry +0x0C is (a grade or state code the platform method at vtable +72 compares).
