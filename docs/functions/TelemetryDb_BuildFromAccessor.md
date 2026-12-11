# TelemetryDb_BuildFromAccessor

- **Address:** `0x1400A1A9C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryDb_BuildFromAccessor(TelemetryDatabase *db)`
- **Callers:** not recorded
- **Callees:** TelemetryDb_BuildStats, TelemetryDb_CheckStats, sub_1400A1EA0, sub_1400A2184

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the engine's telemetry database from the data accessor: objects, properties, event definitions, events and stats.

## Behavior

- V: lists the objects (accessor slot +8) and copies each object's descriptor (slot +16) into the table at db +24; lists the properties (+32) and copies each descriptor (+40) into the table at db +496.
- V: then runs TelemetryDb_BuildEventDefinitions (sub_1400A1EA0, slots +56 / +64, table at db +104), sub_1400A2184 (events, slots +88 / +96) and TelemetryDb_BuildStats; lists the objects again into db +584 and finally TelemetryDb_CheckStats on db +664; sets the built flag db +8.

## State touched

- Calls: [TelemetryDb_BuildStats](TelemetryDb_BuildStats.md), [TelemetryDb_CheckStats](TelemetryDb_CheckStats.md)

## Notes

Name is ours (IDB: sub_1400A1A9C). The database is the object at qword_143CD9C58 (class DataTelemetryDatabase of the engine's telemetry library).

## Open questions

None recorded.
