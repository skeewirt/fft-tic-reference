# GameTelemetryManager_Construct

- **Address:** `0x1400B2738`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *GameTelemetryManager_Construct(void)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the telemetry manager singleton and stores it in qword_143CD9E78.

## Behavior

- V: writes four vtable pointers into the object: +0 = 0x140703158, +8 = 0x140703168, +16 = 0x140703010 (data accessor), +24 = 0x1407030E8 (achievement accessor). RTTI class: GameTelemetryManager (ffto::Game::Telemetry).
- V: the destructor path sub_1400B4FFC overwrites +24 with the AchievementNexAccessor vtable (0x140703EA0) and +16 with the DataTelemetryNexAccessor vtable (0x140703F10) before deleting, so the live object is built from those bases.
- V: readiness is tested with sub_1400DF830(qword_143CD9E78 + 8) in the load-wait chain sub_1400B3CC0.

## State touched

- Writes: [g_GameTelemetryManager](../globals/g_GameTelemetryManager.md)

## Notes

Writes g_GameTelemetryManager.

## Open questions

None recorded.
