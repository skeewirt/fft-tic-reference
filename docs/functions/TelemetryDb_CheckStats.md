# TelemetryDb_CheckStats

- **Address:** `0x1400A2AFC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryDb_CheckStats(TelemetryStatSet *set)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the stats again and keeps, for each one the accessor describes and the database already holds, a link to the database's stat record.

## Behavior

- V: accessor slot +104 lists the stat keys; slot +112 must return a descriptor; the key is then searched in the database's stat table (db +408) and a {key, record} pair is added to the set (+8).

## Referenced by

- Called by: [TelemetryDb_BuildFromAccessor](TelemetryDb_BuildFromAccessor.md)

## Notes

Name is ours (IDB: sub_1400A2AFC).

## Open questions

None recorded.
