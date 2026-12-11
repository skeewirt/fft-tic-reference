# AchievementManager_ForEachDescriptorB

- **Address:** `0x1400DCA44`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementManager_ForEachDescriptorB(void *manager)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks the achievement manager's descriptor array and reads the achievement key and the telemetry key of each.

## Behavior

- V: walks the array at manager +32 with a stride of 24 and reads descriptor[0] and descriptor[1].

## Open questions

? what it does with them (the body was read only for which descriptor fields it touches).
