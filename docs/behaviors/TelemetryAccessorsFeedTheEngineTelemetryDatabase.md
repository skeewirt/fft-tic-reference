# TelemetryAccessorsFeedTheEngineTelemetryDatabase

- **Kind:** observed behaviour
- **Scope:** engine (platform telemetry)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GameTelemetryManager_Construct](../functions/GameTelemetryManager_Construct.md), [AchievementManager_MergeTelemetryState](../functions/AchievementManager_MergeTelemetryState.md), [GameTelemetryManager](../structs/GameTelemetryManager.md), [TelemetryTablesAreListedByAccessors](TelemetryTablesAreListedByAccessors.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The telemetry manager's data accessor is handed to the engine's own telemetry database, which reads every telemetry table through it at start-up and builds its object, property, event-definition, stat and stat-extraction tables; the stats are then pushed to Steam by name.

## Behavior

- V: the data accessor (vtable 0x140703010, at manager +16) and the achievement accessor (0x1407030E8, at +24) are sub-objects of the manager; the manager's readiness step sub_1400DF830 stores the data accessor into the telemetry database object (qword_143CD9C58 +776).
- V: the database calls the accessor's slots through that pointer: sub_1400A1A9C (objects +8 / +16, properties +32 / +40), sub_1400A1EA0 (event definitions +56 / +64, table at database +104), sub_1400A2184 (events +88 / +96), sub_1400A27A4 (stats +104 / +112, stat extractions +120 / +128) and sub_1400A2AFC; this runs when the database is built at start-up.
- V: sub_1400A27A4 parses a stat's start_value (and its two optional value strings) with the type its value_type selects (sub_1400A0FCC: 1 int32, 2 int64, 3 uint32, 4 uint64, 5 float, 6 double), and files each stat extraction under its event definition with its two properties (telemetry_property, telemetry_property_2), its match value (parsed with the first property's value_kind) and its stat key (telemetry_stat).
- V: the Steam platform layer (sub_14009F988, slot 12 of the DataTelemetryPlatformImplementSteam vtable) asks the accessor for a changed stat's name (slot +192, TelemetryStat name) and passes name and value to sub_14009FE18, which calls ISteamUserStats GetStat and SetStat and raises the Steam stat only when the new value is higher.
- V (seen live 2026-12-11): tracepoints on the getters recorded one call each of the TelemetryStat name getter (0x1400E1190), the achievement lister by stat key (0x1400E13D8, called by TelemetryAchievements_OnStatChanged) and the platform_achievement_id getter (0x1400E16CC) during world-map play; the action that triggered them was not pinned down.
- V: the achievement platform query in AchievementManager_MergeTelemetryState reads platform_achievement_id (+0x0C) itself. When a stat changes, TelemetryAchievements_OnStatChanged lists the achievements whose telemetry_stat (+0x24) is that stat, compares the stat with quantity_text by the comparison column (+0x28) and unlocks them; TelemetryStat_Update applies an extracted value by the stat's update_mode and clamps it to min_value / max_value.

## Notes

The calls go through the database's stored pointer, which a search for the manager global does not find.

## Open questions

? which game events fire updateTrophy (event definition 7) and what stat +0x0C, stat extraction +0x0C and the two optional stat values do inside the database.
