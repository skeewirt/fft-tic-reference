# TelemetryStat_Update

- **Address:** `0x1400A0EB0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool TelemetryStat_Update(int mode, DataTelemetryProperty *value, DataTelemetryProperty *in, DataTelemetryProperty *min, DataTelemetryProperty *max)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Changes a stat's value by its update mode, then clamps it to its limits.

## Behavior

- V: mode 1 assigns; 2 assigns when value < in (keeps the highest); 3 assigns when value > in (keeps the lowest); 4 adds; 5 calls the value's step slot (+88, nothing for the numeric kinds); the kinds of value and in must match (else false).
- V: then, when min is set and min > value, value = min; when max is set and max < value, value = max; returns true.

## Referenced by

- Called by: [TelemetryDb_ApplyExtractions](TelemetryDb_ApplyExtractions.md)

## Notes

Name is ours (IDB: sub_1400A0EB0). DataTelemetryProperty slots: +8 kind, +24 ==, +32 !=, +40 <, +48 <=, +56 >, +64 >=, +72 assign, +80 add.

## Open questions

None recorded.
