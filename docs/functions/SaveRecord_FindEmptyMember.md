# SaveRecord_FindEmptyMember

- **Address:** `0x140275254`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int SaveRecord_FindEmptyMember(void)`
- **Callers:** Guild_MakeCandidates, Guild_RemoveHired, sub_14027528C
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds an empty save record of the members.

## Behavior

- V: returns the first of the records 0..49 whose byte +1 is 0xFF, or -1.

## Open questions

None recorded.
