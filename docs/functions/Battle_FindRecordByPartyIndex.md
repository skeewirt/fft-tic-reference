# Battle_FindRecordByPartyIndex

- **Address:** `0x1403033CC`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint8_t *Battle_FindRecordByPartyIndex(int partyIndex)`
- **Callers:** Deployment_FindPlacedUnitArea, Deployment_MoveCursorToFreeCell, Deployment_PlaceUnitAtCursor, sub_1401F3858, Deployment_ConfirmPlacement
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the battle record of a party record.

## Behavior

- V: returns the first of the records 0..20 whose slot byte (+1) is not 0xFF and whose +2 is the given party record, or null.

## Referenced by

- Called by: [Deployment_ConfirmPlacement](Deployment_ConfirmPlacement.md)

## Open questions

None recorded.
