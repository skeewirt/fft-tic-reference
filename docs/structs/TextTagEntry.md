# TextTagEntry

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of the text tag table (65 entries at 0x14066F710) that the text manager registers by name.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="name"></a>`0x0` | name | `char*` | V | Tag name; registered as name -> {id = index, flag}. |
| <a id="flag"></a>`0x8` | flag | `uint64` | V | Only zero / non-zero is used. Stock: 0 for cmt, b, i, left, center, right, just, color, invisible (the tags that wrap text); 1 for the others (I: the tag stands alone). |

## Behavior

- V: TextManager_Construct registers entries 0..64 (loop below 0x41); the entries from 65 on (of, to, a, or, by, in, with, ...: pointers in both halves) belong to another object and are never read here.

## Referenced by

- Observed behaviours: [EventAndTextTagStringsAreShared](../behaviors/EventAndTextTagStringsAreShared.md)
- Read by: [TextManager_Construct](../functions/TextManager_Construct.md)

## Open questions

None recorded.
