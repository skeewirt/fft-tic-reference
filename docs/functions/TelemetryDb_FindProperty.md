# TelemetryDb_FindProperty

- **Address:** `0x14009ECC8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *TelemetryDb_FindProperty(TelemetryDatabase *db, int key)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a telemetry property by key in the database's property table (db +496); returns the record or null.

## Behavior

- V: same hash walk as TelemetryDb_FindEventDefinition on the map whose list head is db +512 and mask db +560.

## Referenced by

- Called by: [TelemetryDb_BuildStats](TelemetryDb_BuildStats.md)

## Notes

Name is ours (IDB: sub_14009ECC8).

## Open questions

None recorded.
