# BTurn_IsTurnClosed

- **Address:** `0x1403107A4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `BOOL BTurn_IsTurnClosed(int slot)`
- **Callers:** BattleTurn_EndEventCheck, sub_140204A1C, sub_14020BCF0, sub_140210AF0
- **Callees:** BTurn_StatusFlags

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a unit no longer has its turn.

## Behavior

- V: 1 for an empty record (+0x01 = 0xFF).
- V: when BTurn_StatusFlags answers with any of the bits 0xD: clears +0x1B8 (the unit's turn flag) and returns 1.
- V: else returns 1 when +0x1B8 is 0.

## State touched

- Calls: [BTurn_StatusFlags](BTurn_StatusFlags.md)

## Notes

Was sub_1403107A4.

## Open questions

None recorded.
