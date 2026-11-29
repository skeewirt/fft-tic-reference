# g_SelectedShopIndex

- **Kind:** global
- **Address:** `0x141811684`
- **Area:** [Items and shops](../areas/items.md)
- **Type:** `uint16`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The selected shop number the shop screens pass to Shop_BuildItemList and sub_1402D7640.

## Behavior

- V: sub_1402D7640, sub_14036A9D8 and sub_14036C3EC read it as the shop argument (sub_14036C49C reaches it through sub_14036C3EC).
- V (seen live 2026-11-28): 9 in Dorter's Outfitter, 6 in Gariland's; it is the shop number s of the item shop masks (ItemShopMaskRow).

## Referenced by

- Read by: [sub_140287D9C](../functions/sub_140287D9C.md), [sub_1402D7640](../functions/sub_1402D7640.md), [sub_14036A9D8](../functions/sub_14036A9D8.md), [sub_14036C3EC](../functions/sub_14036C3EC.md)
- Written by: [Shop_Open](../functions/Shop_Open.md)

## Open questions

None recorded.
