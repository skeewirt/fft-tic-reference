# EventLookSet_Select

- **Address:** `0x1402459E0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventLookSet_Select(unsigned int setId)`
- **Callers:** EventScript_Run
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses the set of eight portraits an event's balloons can show in place of their speakers' own.

## Behavior

- V: copies 32 bytes (eight face numbers) of the set from the table EventGenericLookSets (0x1407141E0) into the active set (0x1437A1348), which EventBalloon_FaceOfUnit reads.
- V: an id above 7 fills the pool from a default constant instead.

## Referenced by

- Called by event opcodes: [0x50](../opcodes/README.md)
- Reads tables: [EventGenericLookSets](../tables/EventGenericLookSets.md)

## Open questions

None recorded.
