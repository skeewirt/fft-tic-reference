# EventIdDatabase

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The object in g_EventIdDatabase: a map from event number to the ScenarioId row that holds its dialogue file, with the group lists used to load the texts of related events together.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="second_vtable"></a>`0x8` | second_vtable | `pointer` | V | Second vtable (0x140713608); its slot 2 is a thunk that calls EventIdDatabase_Build with the object address minus 8. |
| <a id="event_to_scenario_map"></a>`0x10` | event_to_scenario_map | `struct` | V | Hash map event number -> ScenarioId row key (max load factor 1.0; list end +32, buckets +56, mask +80, max index +88). |
| <a id="group_lists"></a>`0x68` | group_lists | `struct` | V | Group lists read by ScenarioText_LoadForEvent (the other events whose texts are loaded with an event's). |
| <a id="events_without_number"></a>`0x78` | events_without_number | `struct` | V | List of the EventId row keys whose word +4 is -1. |
| <a id="built"></a>`0x90` | built | `uint8` | V | Set once EventIdDatabase_Build has run. |

## Behavior

- V: the first vtable is 0x140713648; the map is filled from the ScenarioId event_ids lists, the group lists from the EventId rows.

## Notes

Constructor: EventIdDatabase_Construct.

## Open questions

? how the group lists (+104 decimal) are built (sub_1401DC6A8 and sub_1401DD090 were not read).
