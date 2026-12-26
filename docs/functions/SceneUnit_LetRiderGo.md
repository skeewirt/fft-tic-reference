# SceneUnit_LetRiderGo

- **Address:** `0x1401FB338`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char SceneUnit_LetRiderGo(uint8_t *unit)`
- **Callers:** sub_1401FBAB0, sub_1401FBE90, sub_1401FDD7C, sub_1401FE59C
- **Callees:** SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a rider off its mount in the picture, without refreshing the two units' status visuals.

## Behavior

- V: does nothing unless bits 0 and 1 of +0x12C read 1 (the unit rides).
- V: clears bit 1 of the unit's +0x15C, its byte +0x12A, bits 0 and 1 of +0x12C and the partner's slot +0x140; the partner, when it is drawn, loses the same two bits and its +0x140.
- V: SceneUnit_ReleasePartner does the same and calls SceneUnit_ApplyStatusVisuals for both.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Notes

Name is ours. Source: exe code read 2026-12-26. Read whole.

## Open questions

None recorded.
