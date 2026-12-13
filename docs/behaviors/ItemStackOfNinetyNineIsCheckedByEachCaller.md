# ItemStackOfNinetyNineIsCheckedByEachCaller

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [Inventory_AddWithOverflow](../functions/Inventory_AddWithOverflow.md), [Inventory_SellOverflow](../functions/Inventory_SellOverflow.md), [Party_AnyItemBelow99](../functions/Party_AnyItemBelow99.md), [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md), [BattleSpoils_Award](../functions/BattleSpoils_Award.md), [Inventory_ReturnItem](../functions/Inventory_ReturnItem.md), [ShopItemList_DrawRow](../functions/ShopItemList_DrawRow.md), [Party_AddGil](../functions/Party_AddGil.md), [g_InventoryCounts](../globals/g_InventoryCounts.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

No item may be held more than 99 times (the bag count plus the copies the party wears). The bag count is a byte and its adder has no limit: each place that gives, sells or shows items carries its own 99 (or 100 = 99 + 1).

## Behavior

- V (code read): a gain while the bag + worn copies are already 99 is paid in gil (the item's sale price) instead: cmp eax, 63h after Item_CountOwnedAndEquipped in BattleMsg_Dispatch (0x140238E4E), BattleSpoils_Award (0x1402CA04C), Inventory_ReturnItem (0x14030CF05), sub_140323D1C (0x140323F8B) and sub_140364408 (0x140364667); AfterBattle_StoreUnits, sub_1402C8010 and sub_1402C80D8 test 100 (cmp eax, 64h at 0x1402C62B2, 0x1402C8075, 0x1402C8171).
- V (code read): Inventory_AddWithOverflow adds, then sells the part above 99 (lea ebp, [rax-63h] at 0x14010109B) through Party_AddGil and cuts the bag count; Inventory_SellOverflow does the same for every id over 99 (cmp eax, 63h / lea edi, [rax-63h] at 0x1402846F0 / 0x1402846FC).
- V (code read): Party_AnyItemBelow99 returns 1 when any id reaches 100 (cmp byte, 64h at 0x1402D678D).
- V (code read): the Outfitter: sub_14019A6D0 sets the most one purchase may buy to min(gil / price, 99 - held) (mov ecx, 63h at 0x14019A73C) and sub_14019A7A8 refuses a row whose held count is 99 with message 0x1F7 (0x14019A820); sub_1402A6710 marks a row full at 99 (0x1402A69A3, 0x1402A69B6) and ShopItemList_DrawRow draws it so (0x1402A580D).
- V (code read): the Poachers' Den: sub_1401AEEF0 (it rebuilds the list with PoachList_Build) sets the most to min(gil / price, the stock, 99 - held) (mov eax, 63h at 0x1401AF217) and sub_1401AF7CC refuses at 99 with message 0x231 (0x1401AF923).
- V (seen live 2026-11-30, the Dorter Outfitter, Potion): with these 99s raised to 110 for a test and 100 Potions held, the row stayed buyable, the amount stepped down from 1 to 10, buying 10 made 110 for 500 gil, and the next try said 'Cannot hold any more of this item.' (message 0x1F7).
- I: the compares are sign-extended bytes, so no value above 127 fits them as they are.

## Open questions

None recorded.
