# Errand_LoadRecord

- **Address:** `0x1402CCDC4`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void Errand_LoadRecord(uint16_t *out, int errandIndex)`
- **Callers:** Errand_IsAvailable, Errand_ComputeRewards, `sub_1402ED078`, `sub_1402ED7E0`, `Errand_IsAnnounced`, `sub_1402EE1C8`, `ErrandUnitPick_Input`, `sub_14036E5DC`, `sub_14037131C`, `sub_140377E9C`
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies one 23-byte errand (dispatch) definition out of the executable's errand data block into 23 16-bit words, resolving the two fee fields.

## Behavior

- V: the block starts with an offset table; the first offset locates the array of 23-byte records (96 records, one per errand).
- V: each byte of record `errandIndex` is widened to a 16-bit word in out[0..22].
- V: out[4] and out[5] are then replaced by entries of the 16-bit price table whose offset is the block's second offset (fee components).
- I: the 96 records match the 96 errand flags (event variables 864..959).
- V: used by Errand_IsAvailable, Errand_ComputeRewards, the board builders and several UI and start functions.
- V: over all its callers (the shared record g_ErrandRow and the three functions that load into a buffer of their own: Errand_IsAvailable, Errand_IsAnnounced, sub_14036E5DC) words 0, 1, 2, 4..12, 16, 17, 19, 21 and 22 are read; words 3, 13, 14, 15, 18 and 20 are read by no function.
- V: header entries 7 (level table) and 14 (tail list) of the block have no reader at all: no operand, raw or data reference lands on them; the other header entries are read by Errand_LoadRecord (0, 1), Errand_ReactionPose (2), Errand_ScoreParty (3..6), Errand_ComputeRewards (8, 9, 12, 13) and Errand_RollBonusLoot (8..11).
- V: word 7 (the day count column of the record) is the most days the player may choose: the board builder (Errand_BuildBoardEntry, not this body) takes it into board entry +0x154 and ErrandDays_Step clamps the picker to it.

## Referenced by

- Called by: [ErrandUnitPick_Input](ErrandUnitPick_Input.md), [Errand_BuildBoard](Errand_BuildBoard.md), [Errand_ComputeRewards](Errand_ComputeRewards.md), [Errand_IsAnnounced](Errand_IsAnnounced.md), [Errand_IsAvailable](Errand_IsAvailable.md), [Errand_Recall](Errand_Recall.md), [Errand_SelectBoardEntry](Errand_SelectBoardEntry.md), [sub_14036E5DC](sub_14036E5DC.md)
- Observed behaviours: [ErrandBlobReaders](../behaviors/ErrandBlobReaders.md), [ErrandStateIsSpreadOverFiveStores](../behaviors/ErrandStateIsSpreadOverFiveStores.md)
- Reads tables: [ErrandBlob](../tables/ErrandBlob.md)

## Notes

Its three blob operands are at 0x1402CCDC4, 0x1402CCDCB and 0x1402CCDF8; the header offsets it reads are data in the table.

Field meanings by word: 0 category, 1 type, 2 errand number, 4 and 5 fee components, 6 base day count, 9 JP tier, 10 treasure pool, 11 bonus roll, 12 gil tier, 16 town, 17 condition flags, 19 featured-unit selector, 21 story threshold, 22 reference errand.

## Open questions

? what the six unread words (3, 13, 14, 15, 18, 20) were for; word 7 is read (the most days a dispatch may take).
