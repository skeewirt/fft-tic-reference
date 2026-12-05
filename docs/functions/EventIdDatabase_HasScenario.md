# EventIdDatabase_HasScenario

- **Address:** `0x1401DC240`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int EventIdDatabase_HasScenario(EventIdDatabase *obj, int event)`
- **Callers:** ScenarioText_LoadForEvent
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether an event number has a ScenarioId row.

## Behavior

- V: FNV-1a hash of the event number, then a bucket walk of the map at object +16.

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Called by: [ScenarioText_LoadForEvent](ScenarioText_LoadForEvent.md)

## Open questions

None recorded.
