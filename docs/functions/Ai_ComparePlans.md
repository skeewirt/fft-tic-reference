# Ai_ComparePlans

- **Address:** `0x1403217B4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Ai_ComparePlans(const uint8_t *planA, const uint8_t *planB)`
- **Callers:** sub_1403218BC, sub_14038A410
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Says whether the first of two plans is the better one.

## Behavior

- V: compares the plans' result dword (+28) part by part and stops at the first difference: the byte +28, then the worth (signed word +30), then the hit chance (byte +29); the greater wins. So the hit chance decides only between plans of the same worth.
- V: when all three are equal, the byte the AI keeps for each plan's tile decides.

## Notes

Name is ours.

## Open questions

? the tile byte (the move pass writes it, not read).
