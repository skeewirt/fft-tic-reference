# StoryDismissesPartyUnitsByCharacterByte

- **Kind:** observed behaviour
- **Scope:** engine (story event scripts)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventScript_Run](../functions/EventScript_Run.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A story scene takes a unit out of the party with event opcode 0x7A, which finds the first live unit-save entry whose first byte (the character byte) equals its operand and marks it empty; the job is not compared. In the stock Enhanced scripts every use names a story character's byte, never the generic male (0x80) or female (0x81) byte, so no stock scene removes a generic unit.

## Behavior

- V: opcode 0x7A compares its 16-bit operand with the first byte of each unit-save entry, takes the first live match, counts its seven item bytes back into the inventory (each count capped at 99) and marks the entry empty; it acts only while event variable 508 reads 0.
- V (EventScript_Run, case 122): the search runs over save records 1 to 53: record 0 (the leader's) is never matched, and the guest records 50 to 53 are.
- M: walked with the game's operand-length table, all 560 stock Enhanced event scripts end cleanly; opcode 0x7A occurs 10 times in 9 scripts, with the operands 4 (event 90), 7 (event 58), 12 and 52 (event 158), 23 (events 135 and 138), 25 (event 281), 34 (event 165), 48 (event 233) and 72 (event 489). The high operand byte is 0 in every use.
- I: because the match is on the character byte, a unit whose byte is a story character's is removed whatever job it holds, and a unit with the generic byte is never matched by a stock scene.

## Open questions

? which character each of the ten operands names (the character-byte name table was not read here); ? what event variable 508 holds when it is not 0.
