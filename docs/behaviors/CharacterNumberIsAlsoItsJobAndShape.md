# CharacterNumberIsAlsoItsJobAndShape

- **Kind:** observed behaviour
- **Scope:** engine (what one character byte stands for)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_ResolvePreviewShape](../functions/Unit_ResolvePreviewShape.md), [JobList_Build](../functions/JobList_Build.md), [Party_GetUnitJobId](../functions/Party_GetUnitJobId.md), [Job_IdToIndex](../functions/Job_IdToIndex.md), [Unit_GetFaceIndex](../functions/Unit_GetFaceIndex.md), [PartyUnit_BuildJobRecord](../functions/PartyUnit_BuildJobRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A story character's byte is at the same time its own job's id, its sprite shape and its row in the face, portrait code and CharaName tables: the game has no separate list of characters. Below 74 every number is a story job's id; 74..93 are the generic jobs and 94..173 the monster jobs; so the only numbers below 74 that no stock entry uses are 53 and 57.

## Behavior

- V: own job: any byte other than 0x80, 0x81 and 0x82 is its own job's id (record UnitOwnJobComesFromItsCharacterMarker); every job below 74 shares job index 0 with Squire.
- V: shape: a byte up to 0x80 other than 0x80 is the sprite shape itself (Unit_ResolvePreviewShape).
- V: face: a byte below 0x4A indexes the face table; portrait: a byte below 0x80 indexes the portrait code table; name and voice: the unit's name number, which a story entry sets to the same number as its byte in most entries.
- M (stock exe.job): 74..93 are the generic jobs (Squire .. Mime), 94..154 and 169..173 monster jobs, the others empty rows; so a byte of 74..127 would have a generic or monster job as its own job.
- M (stock exe.sprite.set_by_shape): the shapes 51, 53..57, 73..95 and 160..169 read 0 there, and the stock battles draw some of 163..169, so a 0 there does not say that a shape has no sprite; 96..133 are the generic jobs' sprites (a generic unit's shape is its marker + 2 x (job + 38)).
- M (stock entry files): below 74 only 53 and 57 are used by no entry; job row 53 has data (skillset 6), job row 57 is empty; CharaName rows 53..59 have no name and no voice.
- M (the 560 stock enhanced event scripts, walked with the game's operand lengths; the operands of the 29 instructions whose operand names a unit): no instruction names 53 or 57; the dismiss instruction 0x7A names 4, 7, 12, 23, 25, 34, 48, 52 and 72.
- I: so a new character with a byte of its own, as the game makes one, can only take 53 or 57; a byte of 74..127 is read as a story character by the 0x80 readers and as a generic unit by the 0x4A readers, and has a generic or monster job as its own job.

## Open questions

None recorded.
