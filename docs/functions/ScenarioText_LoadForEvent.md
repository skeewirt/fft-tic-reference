# ScenarioText_LoadForEvent

- **Address:** `0x1401DAE20`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ScenarioText_LoadForEvent(EventIdDatabase *obj, int event)`
- **Callers:** EventScript_LoadIntoBuffer
- **Callees:** EventIdDatabase_HasScenario, EventIdDatabase_GetScenario, ScenarioText_FindLoaded, ScenarioText_Load, ScenarioText_ReleaseAll

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the dialogue text file(s) of an event before its script runs (EventScript_LoadIntoBuffer calls it when g_ShopModeGate is 1).

## Behavior

- V: when the event is in the map (EventIdDatabase_HasScenario true, EventIdDatabase_GetScenario), the scenario key's text is made current (ScenarioText_FindLoaded, ScenarioText_ReleaseAll, ScenarioText_Load), then the texts of the other events of the same group (the group lists at object +104, read here) are loaded too.

## State touched

- Calls: [EventIdDatabase_HasScenario](EventIdDatabase_HasScenario.md), [EventIdDatabase_GetScenario](EventIdDatabase_GetScenario.md), [ScenarioText_FindLoaded](ScenarioText_FindLoaded.md), [ScenarioText_Load](ScenarioText_Load.md), [ScenarioText_ReleaseAll](ScenarioText_ReleaseAll.md)
- Reads: [g_EventIdDatabase](../globals/g_EventIdDatabase.md)

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Observed behaviours: [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md)

## Open questions

None recorded.
