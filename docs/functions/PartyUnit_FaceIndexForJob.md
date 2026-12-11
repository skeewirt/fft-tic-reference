# PartyUnit_FaceIndexForJob

- **Address:** `0x1402897B4`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int PartyUnit_FaceIndexForJob(short job, ...)`
- **Callers:** PartyUnit_GetFaceRecord
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Maps a job id to the face (portrait) record index of a generic unit.

## Behavior

- V: a job id of 52 or less gives the byte g_PartyFaceIndex[job]; 0x5B gives 58, 0x5C gives 59 and 0x5D (Mime) gives 60, each plus 1 when the second argument (a sex flag) is non-zero; other ids below 0xA0 give 2*job - 124; 162 and 163 give 88 and 89 with no sex adjustment; every other id gives 2*job - 236.
- V: when the caller passes an output record it receives a copy of the 12-byte face record (the qword at +0 and the dword at +8) at 0x14028986A and 0x140289878.

## Referenced by

- Called by: [Unit_GetFaceIndex](Unit_GetFaceIndex.md)
- Reads tables: [PartyFaceIndex](../tables/PartyFaceIndex.md), [PartyFaceRecords](../tables/PartyFaceRecords.md)

## Open questions

None recorded.
