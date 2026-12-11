# AchievementManager_LoadTelemetryLinks

- **Address:** `0x1400DEAC0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AchievementManager_LoadTelemetryLinks(void *managerPlus8)`
- **Callers:** sub_1400B426C (the load-wait chain, called with g_GameAchievementManager + 8)
- **Callees:** Achievement_LookupTelemetryRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the achievement manager's descriptor array and pairs each descriptor with its platform achievement object.

## Behavior

- V: calls Achievement_LookupTelemetryRow(a1, a1 + 16); a1 is the manager (g_GameAchievementManager) + 8, so the descriptor count lands at manager +24 and the 24-byte descriptors at manager +32.
- V: then walks the 50 platform achievement object pointers in a static array of qwords (0x143CDA0F0 .. 0x143CDA1F8), asks each object's virtual slot +8 for its id and compares it with descriptor[0] (the achievement key); on a match it inserts (achievement key -> object pointer) into the hash map at manager +1224 through sub_1400E1ADC (AchievementHashMap_Insert).
- V: sub_1400E1ADC hashes the 4-byte key and stores only the object pointer in the node; it reads only descriptor[0].

## State touched

- Calls: [Achievement_LookupTelemetryRow](Achievement_LookupTelemetryRow.md)
- Writes: [g_GameAchievementManager](../globals/g_GameAchievementManager.md)

## Notes

Writes manager +24, +32.. and the hash map at +1224.

## Open questions

? what the platform object ids are beyond matching the achievement key.
