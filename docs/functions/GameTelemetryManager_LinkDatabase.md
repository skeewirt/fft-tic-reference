# GameTelemetryManager_LinkDatabase

- **Address:** `0x1400DF830`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool GameTelemetryManager_LinkDatabase(ManagerInterface *self)`
- **Callers:** sub_1400B3CC0 (start-up readiness chain)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The telemetry manager's readiness step: hands the manager's data accessor to the engine's telemetry database.

## Behavior

- V: stores the data accessor interface (the manager object +16, passed as this + 8 from the +8 interface) into the telemetry database object at qword_143CD9C58 +776; the database then reads every telemetry table through it (behaviour TelemetryAccessorsFeedTheEngineTelemetryDatabase).
- V: it is the manager's entry in the start-up readiness chain (sub_1400B3CC0 calls it through g_GameTelemetryManager + 8).

## Notes

Name is ours (IDB: sub_1400DF830).

## Open questions

None recorded.
