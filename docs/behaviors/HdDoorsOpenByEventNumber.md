# HdDoorsOpenByEventNumber

- **Kind:** observed behaviour
- **Scope:** engine (story scenes on HD maps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [0x55](../opcodes/README.md), [EventWork_RunCommand](../functions/EventWork_RunCommand.md), [MapMesh_EventSwitchesParts](../functions/MapMesh_EventSwitchesParts.md), [MapAnim_EventStartsAnims](../functions/MapAnim_EventStartsAnims.md), [NxdDataRefinedBgMeshNodeRow](../structs/NxdDataRefinedBgMeshNodeRow.md), [NxdDataRefinedBgAnimRow](../structs/NxdDataRefinedBgAnimRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

In a story scene a door or gate of an HD map opens through a list in the code: which parts change places and which picture animations start is chosen by the event's number.

## Behavior

- V: event instruction 0x55 (record, value) runs work command 131 with the map's animation record of that number (resource file offset 27). A record of type 5 to 12 calls the two lists; one of type 13 to 20 does so on event 14 only.
- V: the lists know the events 2, 4, 6, 14, 45, 54, 58, 77, 79, 117, 147, 156, 160, 167, 172, 193, 205, 217, 233, 243, 249, 251, 275, 283, 302, 345, 374, 396, 429, 434 and 436. On any other event the instruction moves only the original picture, which an HD map does not show.
- V: the shown and hidden parts are the doorOP and doorCL kind of parts: one drawn open, one shut.

## Open questions

None recorded.
