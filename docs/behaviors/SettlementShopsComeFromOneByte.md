# SettlementShopsComeFromOneByte

- **Kind:** observed behaviour
- **Scope:** engine (town menu per settlement)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [TownMenu_BuildItems](../functions/TownMenu_BuildItems.md), [PackedBlock766_Load](../functions/PackedBlock766_Load.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Whether a settlement's town menu offers the Outfitter, Tavern and Warriors' Guild is one byte per settlement (+3 of the 4-byte records at 0x140693530, 44 settlements): 1 lists them; with any other value the settlement has no menu.

## Behavior

- V (TownMenu_BuildItems): settlement 22 lists its own floor items; any other settlement lists Outfitter, Tavern and Warriors' Guild (text 47197..47199) only when byte +3 is 1, and the Poachers' Den after them when event variable 144 is set and the Town row byte +50 is set.
- V: byte +2 is the settlement's block of packed file 766 plus one (0 = none); the world-map menu loop loads it with PackedBlock766_Load; two other readers use it only while g_ShopModeGate is 0. Bytes +0 and +1 have no reader (stock 0).
- V (stock rows): settlements 0..14 have byte +3 = 1 and byte +2 = 1..15; 15..42 have 2 (byte +2 mostly 0; 0x10, 0x5B, 0x11, 0x5A on four of them); 43 has 0.
- V (seen live 2026-12-05): Dorter's byte +3 set to 0 left 'Enter Settlement' without effect; set back to 1, the next press opened the town menu.

## Open questions

? what the blocks of packed file 766 hold.
