# EventGenericLookSets

- **Kind:** table
- **Area:** [Event system](../areas/event-system.md)
- **Storage:** Executable
- **Address:** `0x1407141E0`
- **Rows:** 8 rows of 32 bytes
- **Keyed by:** look set id 0..7 (event script argument)
- **Read by:** [EventLookSet_Select](../functions/EventLookSet_Select.md)
- **Row layout:** [EventGenericLookSet](../structs/EventGenericLookSet.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Eight sets of eight portraits a speech balloon can show in place of its speaker's own. Verdict: designer-data.

## Behavior

- V: 8 x 32 bytes = 0x100 to the next symbol; guard id <= 7
- V: sub_1402459E0 (from EventScript_Run): copies row id into the active look pool 0x1437A1348 (id > 7: a default row)
- V (2026-12-28): opcode 0x50 chooses the set; EventBalloon_FaceOfUnit and sub_14021FA50 take the face number of a balloon from it when opcode 0x10 asks for portrait 1 to 8 (its operand minus one is the index)
- V (seen live 2026-12-28): 183, the face of an old man, fills the places no event of the game asks for

## Notes

Our names. Tags: V layout, I meaning.

## Open questions

- ?: what the words after the eight hold (the events ask for portrait 9 where nobody is to be seen; no picture is drawn then)
