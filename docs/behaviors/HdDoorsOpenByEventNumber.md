# HdDoorsOpenByEventNumber

- **Kind:** observed behaviour
- **Scope:** engine (story scenes on HD maps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [0x55](../opcodes/README.md), [PaletteAnim_StepRecords](../functions/PaletteAnim_StepRecords.md), [EventWork_RunCommand](../functions/EventWork_RunCommand.md), [MapMesh_EventSwitchesParts](../functions/MapMesh_EventSwitchesParts.md), [MapAnim_EventStartsAnims](../functions/MapAnim_EventStartsAnims.md), [NxdDataRefinedBgMeshNodeRow](../structs/NxdDataRefinedBgMeshNodeRow.md), [NxdDataRefinedBgAnimRow](../structs/NxdDataRefinedBgAnimRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

In a story scene a door or gate of an HD map opens through a list in the code: which parts change places and which picture animations start is chosen by the event's number.

## Behavior

- V: event instruction 0x55 (record, value) runs work command 131 with the map's animation record of that number (resource file offset 27). A record of type 5 to 12 calls the two lists at the start; one of type 13 to 20 does so on event 14 only.
- V: there is a third list, in PaletteAnim_StepRecords: parts change places when a picture record has ended, on events 156, 193, 205 and 290. So there are three lists (parts at the start, picture animations at the start, parts at the end of the record), and event 290 is one more known event.
- V: the lists know the events 2, 4, 6, 14, 45, 54, 58, 77, 79, 117, 147, 156, 160, 167, 172, 193, 205, 217, 233, 243, 249, 251, 275, 283, 302, 345, 374, 396, 429, 434 and 436. On any other event the instruction moves only the original picture, which an HD map does not show.
- V: the shown and hidden parts are the doorOP and doorCL kind of parts: one drawn open, one shut.
- V (data): in the maps' records, two records with the same target place are the two states of one door (map 56: 1 shut and 2 open for the first gate, 3 shut and 4 open for the second).
- V (data): a doorOP part carries the picture animation of the opening, a doorCL part that of the shutting; the scene shows the one it needs before it starts the animation.
- V (data): events 69, 235, 298, 384 and 386 play records of their maps and are in no list: with the HD model nothing moves.
- V (data): part 20 of map 56 is the open gate in the variation for day and weather 4 (start_visible 1 there, 0 in the default variation), which is why event 117 has its own case.

## Open questions

None recorded.
