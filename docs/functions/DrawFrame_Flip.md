# DrawFrame_Flip

- **Address:** `0x140274D54`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void DrawFrame_Flip(void)`
- **Callers:** sub_14020E578, sub_140210AF0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches the frame's draw data to the other of its two frames and empties that frame's ordering table.

## Behavior

- V: qword_140DE2BC8 goes from 0x140DE2BE0 to 0x140F96348 and back (two frames of 1,783,656 bytes).
- V: the frame's ordering table is the pointer at frame +1769640: 384 buckets of 16 bytes (6,144 bytes; the tables are at 0x1411A3A70 and 6,144 bytes after); each bucket's link is set to the bucket before it and its count word +10 to 0, bucket 0 to nothing.

## Referenced by

- Observed behaviours: [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Open questions

None recorded.
