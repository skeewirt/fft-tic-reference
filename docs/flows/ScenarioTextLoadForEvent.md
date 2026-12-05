# ScenarioTextLoadForEvent

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the dialogue file of an event is found and loaded before the event's script runs.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1"></a>1 | [EventIdDatabase_Build](../functions/EventIdDatabase_Build.md) | V | Once: maps every event of every ScenarioId row to its row key; EventId rows without an event number go to a list. |
| <a id="2"></a>2 | [ScenarioText_LoadForEvent](../functions/ScenarioText_LoadForEvent.md) | V | Called by EventScript_LoadIntoBuffer when g_ShopModeGate is 1: looks the event up. |
| <a id="3"></a>3 | [EventIdDatabase_HasScenario](../functions/EventIdDatabase_HasScenario.md) | V | FNV-1a hash of the event number and a bucket walk. |
| <a id="4"></a>4 | [ScenarioText_FindLoaded](../functions/ScenarioText_FindLoaded.md) | V | Looks for a loaded text resource whose id equals the row's file key. |
| <a id="5"></a>5 | [ScenarioText_Load](../functions/ScenarioText_Load.md) | V | When not loaded, opens the file and makes it current. |
| <a id="6"></a>6 | [PanzerText_Open](../functions/PanzerText_Open.md) | V | Reuses or creates a text resource and opens the ScionFiles row's file. |

## Notes

After the event's own text, the texts of the other events of the same group are loaded the same way.

## Open questions

None recorded.
