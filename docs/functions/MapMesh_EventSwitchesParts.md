# MapMesh_EventSwitchesParts

- **Address:** `0x1400C9538`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_EventSwitchesParts(unsigned int *meshSet, int event, int record)`
- **Callers:** EventWork_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows one part of the HD map and hides another when an event starts an animation record of the map: the doors that open in story scenes.

## Behavior

- V: does nothing without an HD model. The choice is by the story event's number (scene variable 39) and the record's number, written in the code: events 4, 6, 117, 167, 275 and 429; any other event changes nothing.
- V: a part is shown or hidden through bit 0 of its slot flags, the bit start_visible of the RefinedBgMeshNode row sets.
- V: event 4: record 2 shows part 4 and hides 6, record 1 the other way. 6: record 2 as event 4's. 117: record 2 hides parts 4 and 6 and shows 20. 167: record 0 shows 4 and hides 6, record 1 the other way. 275: record 2 shows 7 and hides 9, record 3 the other way. 429: record 0 shows 5 and hides 7, record 1 the other way. Parts count from 0 in the order of the mesh file.
- V (event / record: shown / hidden): 4 / 1: 6 / 4; 4 and 6 / 2: 4 / 6; 117 / 2: 20 / 4 and 6; 167 / 0: 4 / 6; 167 / 1: 6 / 4; 275 / 2: 7 / 9; 275 / 3: 9 / 7; 429 / 0: 5 / 7; 429 / 1: 7 / 5.

## Referenced by

- Called by: [EventWork_RunCommand](EventWork_RunCommand.md)
- Observed behaviours: [HdDoorsOpenByEventNumber](../behaviors/HdDoorsOpenByEventNumber.md)

## Open questions

None recorded.
