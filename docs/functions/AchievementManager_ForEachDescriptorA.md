# AchievementManager_ForEachDescriptorA

- **Address:** `0x1400DEF58`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementManager_ForEachDescriptorA(void *manager)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Walks the achievement manager's descriptor array and reads the achievement key of each.

## Behavior

- V: walks the array at manager +32 with a stride of 24 and reads descriptor[0] only.

## Open questions

? what it does with the key (the body was read only for which descriptor fields it touches).
