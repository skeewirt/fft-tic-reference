# TextManager_Construct

- **Address:** `0x14007CA38`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TextManager_Construct(void *self)`
- **Callers:** sub_14002ABEC
- **Callees:** memcmp, sub_1400259BC, sub_140025C74, sub_1400766B0, sub_14007E920

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructs the text manager and registers the 65 text tag names with their ids.

## Behavior

- V: for index 0..64 (loop below 0x41) it registers name -> {id = index, flag = (second qword of the entry != 0)} in the manager's name map (+88) from the tag table at 0x14066F710 (16-byte entries: a name pointer and a qword flag).
- V: the entries from 65 on belong to another object and are never read here.
- I: the flag is zero for the tags that wrap text (cmt, b, i, left, center, right, just, color, invisible) and non-zero for the others, i.e. whether the tag stands alone.

## State touched

- Reads: [TextTagEntry](../structs/TextTagEntry.md)

## Referenced by

- Observed behaviours: [EventAndTextTagStringsAreShared](../behaviors/EventAndTextTagStringsAreShared.md)

## Notes

faith::Text::TextManager (vtable set at the start). Name is ours.

## Open questions

None recorded.
