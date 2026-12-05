# EventIdDatabase_GetScenario

- **Address:** `0x1401DC2B8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int EventIdDatabase_GetScenario(EventIdDatabase *obj, int event)`
- **Callers:** ScenarioText_LoadForEvent
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the ScenarioId row key of an event number.

## Behavior

- V: same hash and bucket walk as HasScenario; throws the text 'invalid unordered_map<K, T> key' when the event is absent.

## Referenced by

- Called by: [ScenarioText_LoadForEvent](ScenarioText_LoadForEvent.md)

## Open questions

None recorded.
