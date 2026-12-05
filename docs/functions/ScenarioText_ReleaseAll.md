# ScenarioText_ReleaseAll

- **Address:** `0x1401DB06C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ScenarioText_ReleaseAll(Manager *m)`
- **Callers:** ScenarioText_LoadForEvent
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Releases every loaded scenario text resource and clears the list.

## Behavior

- V: releases every loaded text resource and clears the list.

## Referenced by

- Called by: [ScenarioText_LoadForEvent](ScenarioText_LoadForEvent.md)

## Open questions

None recorded.
