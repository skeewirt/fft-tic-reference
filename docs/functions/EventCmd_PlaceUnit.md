# EventCmd_PlaceUnit

- **Address:** `0x140240B8C`
- **Area:** [Event commands](../areas/event-commands.md)
- **Prototype:** `void EventCmd_PlaceUnit(const uint8_t *operands)`
- **Callers:** EventScript_Run (4), EventSubScript_RunTask
- **Callees:** ScenePreview_FindEntry, ScenePreview_SlotOfIndex, sub_140272F3C, sub_14021F538

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Event script step that puts a battle unit straight onto a tile, with a facing, and moves its sprite there.

## Behavior

- V: operand word 0 names the unit (ScenePreview_FindEntry); nothing happens when the lookup fails.
- V: writes the unit's +0x4F = operand byte 2, +0x50 = byte 3, +0x51 = facing byte 5 & 0x0F with bit 7 = layer byte 4.
- V: then, for the unit's scene slot, stores 4 x facing into the 7-byte row at 0x142FEC580 + 7 x slot (bytes 4 and 6 cleared), calls sub_140272F3C with the tile and sub_14021F538(slot, 4 x facing).

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [ScenePreview_SlotOfIndex](ScenePreview_SlotOfIndex.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140240B8C. Event opcode 0x5F calls it (see EventScript_Run). Unlike Unit_SetTile it writes the tile bytes itself and does not test the target tile.

## Open questions

None recorded.
