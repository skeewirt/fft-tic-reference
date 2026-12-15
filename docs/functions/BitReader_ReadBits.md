# BitReader_ReadBits

- **Address:** `0x1403609F0`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `uint32_t BitReader_ReadBits(int n)`
- **Callers:** JobAbilityList_Build, sub_14028A474, JobScreen_BuildLearnableList, Unit_BuildJobUnlockMask, Party_CountMasteredJobs, JobList_Build, Item_CanUnitEquip, sub_14031E50C
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads n bits, most significant first, from the bit stream the job-list builders point it at (a unit's learned bits).

## Behavior

- V: n = 0 returns 0. The stream pointer is qword_143C49BF0; the bit position (7 = the byte's top bit) is dword_140906AA8; byte_142FF3CA6 = 1 makes the next call start at bit 7 of the pointed byte (the flag is cleared then).
- V: each bit read moves the position down; after bit 0 the pointer moves to the next byte and the position goes back to 7. The pointer and position stay where the last read left them.
- V: the job-list builders point it at a unit's 3-byte learned group of one job (party record +123 + 3 x job index, or work record +162 + 3 x job index) and set the flag, then read one bit per position: position k is bit 7 - k % 8 of byte k / 8. JobList_Build points it at the unlock mask (work record +159) the same way.

## Referenced by

- Called by: [Item_CanUnitEquip](Item_CanUnitEquip.md), [JobAbilityList_Build](JobAbilityList_Build.md), [JobScreen_BuildLearnableList](JobScreen_BuildLearnableList.md), [MessageGlyph_DrawScene](MessageGlyph_DrawScene.md), [Party_CountMasteredJobs](Party_CountMasteredJobs.md), [sub_14028A474](sub_14028A474.md)

## Notes

Name is ours. A second copy with its own state is BitStream_ReadBits (0x140360A74: pointer qword_143C49BF8, position dword_140906AAC, flag byte_142FF3CA7).

## Open questions

None recorded.
