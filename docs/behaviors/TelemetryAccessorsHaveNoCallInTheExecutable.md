# TelemetryAccessorsHaveNoCallInTheExecutable

- **Kind:** observed behaviour
- **Scope:** engine (platform telemetry)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GameTelemetryManager_Construct](../functions/GameTelemetryManager_Construct.md), [AchievementManager_MergeTelemetryState](../functions/AchievementManager_MergeTelemetryState.md), [GameTelemetryManager](../structs/GameTelemetryManager.md), [TelemetryTablesAreListedByAccessors](TelemetryTablesAreListedByAccessors.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The telemetry manager's two accessor interfaces are built into the manager object, but no call to any of their methods was found in the executable: the getters are reached only through their vtables.

## Behavior

- V: the data accessor (vtable 0x140703010, at manager +16) and the achievement accessor (0x1407030E8, at +24) are sub-objects of the manager; the vtable addresses are referenced only by the constructor.
- V: the nine references to the manager global are the constructor, the readiness test, the destructors and the singleton getter; none loads the interface pointers and calls a slot. No call to a getter was found, so the descriptor fields that only these getters copy out have no reader in the executable.
- V: the achievement platform query that does run in the executable asks the platform object for the TelemetryAchievement-en column platform_achievement_id (+0x0C) in AchievementManager_MergeTelemetryState; the other column read inside is achievement_category (+0x24, the category filter of the id lister).

## Open questions

? what the platform side does with the descriptor fields (the stat, stat extraction, object, property and event definition columns).
