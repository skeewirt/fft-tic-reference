# ScenarioText_Load

- **Address:** `0x1401DAF78`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ScenarioText_Load(Manager *m, int key)`
- **Callers:** ScenarioText_LoadForEvent
- **Callees:** PanzerText_Open

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the dialogue text of a ScenarioId row current, opening the file when it is not loaded.

## Behavior

- V: when not loaded: PanzerText_Open(manager, row dword +0x0C), and the resource becomes current (+40).

## State touched

- Calls: [PanzerText_Open](PanzerText_Open.md)

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Called by: [ScenarioText_LoadForEvent](ScenarioText_LoadForEvent.md)

## Open questions

None recorded.
