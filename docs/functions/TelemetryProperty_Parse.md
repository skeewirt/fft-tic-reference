# TelemetryProperty_Parse

- **Address:** `0x1400A1014`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `DataTelemetryProperty *TelemetryProperty_Parse(int kind, const char *text)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Allocates a telemetry property value of the given kind and fills it from text.

## Behavior

- V: kinds 1 to 8 build DataTelemetryProperty<String>, <int>, <unsigned int>, <int64>, <uint64>, <float>, <double> and <bool> (the class names come from the executable's type information); numbers are converted from the text; any other kind returns null.

## Referenced by

- Called by: [TelemetryDb_BuildStats](TelemetryDb_BuildStats.md)

## Notes

Name is ours (IDB: sub_1400A1014). The numbering is the TelemetryProperty value_kind column.

## Open questions

None recorded.
