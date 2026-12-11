# TelemetryTablesAreListedByAccessors

- **Kind:** observed behaviour
- **Scope:** engine (telemetry)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GameTelemetryManager](../structs/GameTelemetryManager.md), [TelemetryEvent_ListEvents](../functions/TelemetryEvent_ListEvents.md), [TelemetryObject_ListObjects](../functions/TelemetryObject_ListObjects.md), [TelemetryStat_ListStats](../functions/TelemetryStat_ListStats.md), [TelemetryProperty_ListProperties](../functions/TelemetryProperty_ListProperties.md), [TelemetryStatExtraction_List](../functions/TelemetryStatExtraction_List.md), [TelemetryEventDef_ListDefinitions](../functions/TelemetryEventDef_ListDefinitions.md), [TelemetryAchievementAccessor_ListIds](../functions/TelemetryAchievementAccessor_ListIds.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The telemetry tables are read only through the telemetry manager's two accessors: list functions that skip reserved keys and incomplete rows, and descriptor functions that copy a row's columns out.

## Behavior

- V: a row is listed only when a gate column is non-zero: TelemetryEvent +0x08, TelemetryObject +0x0C, TelemetryProperty +0x08, TelemetryStat +0x08, TelemetryStatExtraction +0x04, TelemetryEventDefinition +0x08; a named string column must also be non-empty for events (the definition's name), objects (+0x08), stats (+0x04) and achievements (id_text +0x10).
- V: reserved keys are skipped: events 0 and 8, objects 0 and 109, properties 0 and 28, stats 0 and 1050, stat extractions 0 and 50, event definitions 0 and 8; the achievement accessor lists keys 1..0x418 only.
- V: the descriptor functions copy the columns out unchanged; no code inside the image uses the returned numbers beyond the gate tests, so their meaning stays open.
- V: column +0x00 of every one of these tables is 0 on every row and is never read.
- V: the TelemetryAchievementGrade (135) and UDSActivity (313) tables are not fetched by any code.

## Referenced by

- Observed behaviours: [TelemetryAccessorsFeedTheEngineTelemetryDatabase](TelemetryAccessorsFeedTheEngineTelemetryDatabase.md)

## Open questions

? what the gate columns and the other numbers mean to the platform telemetry code that calls the accessors.
