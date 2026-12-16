# MapAnim_EventStartsAnims

- **Address:** `0x1400C729C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapAnim_EventStartsAnims(void *anims, int event, int kind, int record, int value)`
- **Callers:** EventWork_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the HD map's picture animations that play once when an event starts an animation record of the map.

## Behavior

- V: does nothing without the map's animation file. The choice is by the story event's number and the record's number, written in the code; any other event starts nothing. kind is the record's own type less 5.
- V: an animation is started by copying its length and a play word (2, or 1 for the one that goes back) into its running state and clearing the rest.
- V: started by record: events 2 (record 1, with kind 1 and value 0), 45 (3), 79 (1), 147 (0), 160 (0), 172 (1, kind 0), 217 (0), 233 (2), 243 (2), 249 (2), 251 (2), 283 (0), 302 (2), 345 (2), 374 (0), 396 (1) start animation 0; 54 and 58 (1) animation 1; 77 (0) animation 2; 117 (2) animation 5; 156 and 193 (2) animations 0 and 1; 434 (1) animations 1 and 2.
- V: with two ways: 4 (2 starts 0; 1 starts 1, and 0 with word 1), 6 (2 starts 0; 4 starts 3), 167 (0 starts 0; 1 starts 1, and 0 with word 1), 205 (0 starts 2; 1 starts 3, and 2 with word 1; 4 starts 0; 5 starts 1, and 0 with word 1), 275 (2 starts 0; 3 starts 1), 429 (0 starts 0; 1 starts 1), 436 (4 starts 0; 0 starts 1).

## Referenced by

- Called by: [EventWork_RunCommand](EventWork_RunCommand.md)
- Observed behaviours: [HdDoorsOpenByEventNumber](../behaviors/HdDoorsOpenByEventNumber.md)

## Notes

Event 14 has its own case in EventWork_RunCommand for record types 13 to 20: records 0, 1 and 2 start animations 2, 3 and 1.

## Open questions

None recorded.
