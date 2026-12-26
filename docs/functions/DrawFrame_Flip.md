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
- V (2026-12-26): the packet memory (0x200000 bytes, sub_140415AB0) is emptied once a frame (0x140260150). A packet that does not fit gets the address 0, and the writers do not test it (48 places).
- V (2026-12-26): the walk over a frame's pieces (0x14025B1C4) reads of a node the word +10 (0: nothing) and the byte +15: a code below 0x80 is a piece, from 0x80 on a setting for the nodes behind it.

## Referenced by

- Observed behaviours: [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Open questions

None recorded.
