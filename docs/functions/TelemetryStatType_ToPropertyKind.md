# TelemetryStatType_ToPropertyKind

- **Address:** `0x1400A0FCC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int TelemetryStatType_ToPropertyKind(int value_type)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Maps a TelemetryStat value_type to the telemetry property kind used to parse its values.

## Behavior

- V: 1 -> 2 (int32), 2 -> 4 (int64), 3 -> 3 (uint32), 4 -> 5 (uint64), 5 -> 6 (float), 6 -> 7 (double), any other -> 23.

## Referenced by

- Called by: [TelemetryDb_BuildStats](TelemetryDb_BuildStats.md)

## Notes

Name is ours (IDB: sub_1400A0FCC).

## Open questions

None recorded.
