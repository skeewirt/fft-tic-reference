# NewGame_GiveStartItemsUnlessPlus

- **Address:** `0x1402842CC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void NewGame_GiveStartItemsUnlessPlus(void)`
- **Callers:** GameState_ResetParty; EventScript_Run (opcode 0x43 mode 1, which then passes the same flag to sub_140227458, the join of the flagged units).
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a new game its starting items, unless the game is a New Game+ (situation flag 19 set), which keeps the inventory it carried over.

## Behavior

- V: reads situation flag 19 of the situation store qword_143CD9DE0 (byte +171 when bit 0 of +16 is set, else +91); when it is 0 it writes held counts into g_InventoryCounts (one byte per item id): items 240..253 = 5, 1, 1, 1, 1, 1, 1, 2, 1, 1, 1, 1, 1, 2 (four dwords and a word), and items 51, 59, 77, 128, 144 and 172 = 1.
- V: when the flag is set it writes nothing.
- V: flag 19 is the save summary's newGamePlus (SaveWork_PackFromLive copies it to summary byte 30).

## Notes

The name is ours (IDB: sub_1402842CC).

## Open questions

None recorded.
