# TelemetryEventPropertyRef

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One element of the property_refs array (TelemetryEvent +0x0C): names the property value a telemetry event carries.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="kind"></a>`0x0` | kind | `uint16` | V | Row table of the reference: 201 = TelemetryPropertyValue (132), 338 = TelemetryObject (314); other kinds are not handled. |
| <a id="row_key"></a>`0x4` | row_key | `int32` | V | Key of the referenced row. For kind 201 a key of 1 also makes TelemetryEvent_CollectValues return true. |

## Behavior

- V: read by TelemetryEvent_CollectValues; the element count is the event row dword +0x10.

## Open questions

None recorded.
