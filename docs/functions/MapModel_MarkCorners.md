# MapModel_MarkCorners

- **Address:** `0x140254F08`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapModel_MarkCorners(void *entry, void *slots, int count)`
- **Callers:** MapGroup_MarkFaceCorners
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets an entry's bit on the corners that count 8-byte corner slots name.

## Behavior

- V: each slot's word +0 (signed) is a corner number; when it is 0 or more and below the list's corner count (+8 of the list the entry's +8 points to), the entry's bit word (+0) is ORed into the corner's flag word (list +16, 2 bytes a corner).

## Open questions

None recorded.
