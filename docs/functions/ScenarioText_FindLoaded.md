# ScenarioText_FindLoaded

- **Address:** `0x1401DB1E0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *ScenarioText_FindLoaded(Manager *m, int key)`
- **Callers:** ScenarioText_LoadForEvent
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Looks for an already loaded text resource of a ScenarioId row.

## Behavior

- V: a loaded text resource whose id (+40) equals the ScenarioId row's dword +0x0C (column scion_files).

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Called by: [ScenarioText_LoadForEvent](ScenarioText_LoadForEvent.md)

## Open questions

None recorded.
