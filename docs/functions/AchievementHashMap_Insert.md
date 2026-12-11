# AchievementHashMap_Insert

- **Address:** `0x1400E1ADC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementHashMap_Insert(void *map, const int *key, void *const *objectPtr)`
- **Callers:** sub_1400DEAC0 (AchievementManager_LoadTelemetryLinks)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Inserts an (achievement key -> platform achievement object) pair into the manager's hash map at +1224.

## Behavior

- V: hashes the 4-byte key and stores only the object pointer in the node.

## Open questions

None recorded.
