# EquipCategory0IsBareHands

- **Kind:** observed behaviour
- **Scope:** engine (items, battle formulas)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Formula_WeaponAB](../functions/Formula_WeaponAB.md), [Formula_PhysMods](../functions/Formula_PhysMods.md), [sub_140305C18](../functions/sub_140305C18.md), [ItemSprite_LoadPalettes](../functions/ItemSprite_LoadPalettes.md), [BattleAnim_SelectWeaponMotion](../functions/BattleAnim_SelectWeaponMotion.md), [Item_CanUnitEquip](../functions/Item_CanUnitEquip.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Equipment category 0 is bare hands. No stock weapon has it, but a weapon given category 0 fights as a fist: bare-hand damage, the punch, no weapon picture, and Brawler's multiplier on the Monk's skills. Only the multiplier of a plain attack looks at the item instead of its category, so there such a weapon gets none.

## Behavior

- V (data): the item rows of category 0 are 0 (nothing equipped), 254 and 255. Bit 0 of the equipment mask is set for all the generic jobs (74..93), and the Monk's mask has no other hand category.
- V (code): Formula_WeaponAB with category 0 gives A = physical attack and B = physical attack x Brave / 100 (at least 1); the weapon's power is not read.
- V (code): sub_140305C18 (the multipliers of the Monk's skills, Steal EXP, Rush) gives Brawler's x 3 / 2 when the item's category is 0 (0x140305C70); Formula_PhysMods (a plain attack and the weapon formulas) gives it when the action's item word itself is 0 (0x140306E93).
- V (seen live 2026-12-24): a weapon of category 0 and power 50 on a unit of physical attack 6 and Brave 72 previewed 26 without Brawler (6 x 4 = 24, x 1.10 of the play mode): the power counts for nothing. The attack played the punch with empty fists, and the equipment list showed the power 50 as the unit's attack figure all the same.

## Open questions

None recorded.
