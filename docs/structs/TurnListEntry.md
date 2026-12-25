# TurnListEntry

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of a turn order list. g_TurnList and the lists the menus and the timeline build are 40 such entries: who acts, whether it is a pending action, and the time the list is sorted by.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="unit_and_flags"></a>`0x0` | unit_and_flags | `uint8` | V | Bits 0..4 the battle slot; 31 ends the list, so slots 0..30 can be listed. Added to it (TurnList_InsertEntry): 0x40 pending action; 0x20 a pending action that is a jump (the unit's byte +0x1A1 is 18); 0x80 a pending ability whose id is above 255. An empty entry is 0xFF. | [TurnList_InsertEntry](../functions/TurnList_InsertEntry.md) |
| <a id="ability_low"></a>`0x1` | ability_low | `uint8` | V | Low byte of the ability id, written only for a pending action that is not a jump; any other inserted entry keeps the byte that position held. | [TurnList_InsertEntry](../functions/TurnList_InsertEntry.md) |
| <a id="time"></a>`0x2` | time | `uint16` | V | Sort key: tick x 256 - (CT mod 100) + 100 for a turn, tick x 256 for a pending action, 0 for the acting unit; 0xFFFF in an empty entry. | [TurnList_InsertEntry](../functions/TurnList_InsertEntry.md) |

## Behavior

- V: TurnList_Build clears 40 entries to 0xFFFFFFFF and inserts in time order; a full list drops its last entry for an earlier one and refuses a later one.
- V: when fewer than 40 entries were inserted, the rest repeat the slots of the earlier entries in order, with no flags, byte 1 = 0 and the time of the last inserted entry.
- V: mode 1 lists CT turns only and mode 2 pending actions only; mode 3 is passed by BTurn_PreviewAction. TurnList_Build has six callers, all in the menu, forecast and timeline code: neither the turn engine nor the AI builds a list.
- V: 40 is the capacity of the list, not a count of units: a unit that is performing can add up to 39 repeats of its pending action, and one unit can have up to 40 turn entries.
- I: with many units on the field the slowest can be missing from the 40 entries.
- V: besides TurnList_Build's copies, Battle_Init sets byte 0 of the first 9 entries of g_TurnList to 0xFF and sub_140216C04 the first 21.

## Referenced by

- Global instances: [g_TurnList](../globals/g_TurnList.md)

## Open questions

None recorded.
