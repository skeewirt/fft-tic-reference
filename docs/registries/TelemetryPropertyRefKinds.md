# TelemetryPropertyRefKinds

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [TelemetryEvent_CollectValues](../functions/TelemetryEvent_CollectValues.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The kind numbers a TelemetryEvent property reference can carry (TelemetryEventPropertyRef +0) and the table each names.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="property_value"></a>201 | `property_value` |  | V | Key of a TelemetryPropertyValue row (table 132): every string of its string array is appended to the event's values. |
| <a id="object"></a>338 | `object` |  | V | Key of a TelemetryObject row (table 314): its name string is appended. |

## Open questions

None recorded.
