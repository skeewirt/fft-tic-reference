# EquipCardSlotSymbolsAreSheetParts

- **Kind:** observed behaviour
- **Scope:** engine (Status screen, Equip & Abilities)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UnitEquipPanel_FillSlot](../functions/UnitEquipPanel_FillSlot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A card row's slot symbol is one part of the parts sheet ui_common_icon_ability_equip_uitx: the row's symbol node (the card's IconAbilityEquip component) draws the part whose number is written at its +0xF8, taken from the slot kind's nxd.UIEquipAbilitySlot row (column icon).

## Behavior

- V (the game's files, read 2026-12-17): ffto_equip_card.uib names the parts file ui/ffto/common/textureparts/ui_common_icon_ability_equip_uitx (a UITextureParts link); its .utexpt lists 19 parts of a 256 x 204 texture: part 0 the whole texture, parts 1..18 cells of 50 x 50, five to a row from (2, 2), 50 px apart: 1 RHand, 2 LHand, 3 Head, 4 Body, 5 Accessory, 6 Action, 7 Reaction, 8 Support, 9 Move, 10 2Hand, 11 CateAll, 12 Learned, 13 UnLearned, 14 Sword, 15 Shield, 16 CanBeEquipped, 17 Item, 18 Poached.
- V (the game's files): the stock nxd.UIEquipAbilitySlot rows give icon 1..10 for the slot kinds (the two-hand row 10).
- V (seen live 2026-12-11): a part number written by hand into a row's symbol node changed the drawn symbol at once (the reaction row drew the support symbol).

## Open questions

? which other screens draw parts 11..18 of the sheet.
