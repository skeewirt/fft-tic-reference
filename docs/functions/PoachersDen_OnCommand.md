# PoachersDen_OnCommand

- **Address:** `0x14036C874`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachersDen_OnCommand(void)`
- **Callers:** Shop_Open, sub_14036C848
- **Callees:** sub_1400B458C, sub_1401AF7CC, sub_1401AFB88, Inventory_AddCount, Party_AddGil, sub_1401AFC20, sub_1401AFDE4, sub_1400DF354, sub_1402C40BC, sub_1402C4880

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Poachers' Den command handler: reads the screen's command and commits Process Carcasses (the item given, the fee paid) and Sell Carcasses (the price paid), the rest of the cases open its pages.

## Behavior

- V: does nothing while the pause manager holds input (sub_1400B458C(g_PauseManager, 1)).
- V: the command comes from the den's screen object ([[qword_143CD9DA8+16]+344]) through sub_1401AF7CC, with g_SceneIdWord.
- V: command 72 (process): sub_1401AFB88(.., 1) fills item, count and fee; Inventory_AddCount(item, count); Party_AddGil(-fee); sub_1401AFC20 takes the carcasses; then the PoachProcessNotification achievement message (the Steam achievement 'Welcome, Poacher' on the first one, seen in play 2026-12-04).
- V: command 74 (sell): sub_1401AFB88(.., 0) fills the price; Party_AddGil(price); sub_1401AFDE4 takes the carcasses; then the PoachSellNotification message.
- V: commands 13, 14, 15, 16, 18, 19, 38, 39, 40, 41, 75 and 76 post screen messages (sub_1402C40BC, sub_1402C4880): the den's pages and leaving.
- V: it runs every frame while the den's screens are open, whatever the command (seen live 2026-12-07: about 175 calls around one sale).
- V: a Sell Carcasses commit also reads one item count inside the call (Inventory_AddCount with a change of 0) after the price is paid (seen live 2026-12-07; which callee reads it is not identified).

## State touched

- Calls: [Inventory_AddCount](Inventory_AddCount.md), [Party_AddGil](Party_AddGil.md)

## Notes

The name is ours (IDB: sub_14036C874).

## Open questions

? the cases 75 and 76 (75 reads the den object +104 byte +1168 to pick between two messages).
