# ItemWeaponRecord

- **Kind:** structure
- **Area:** [Items and shops](../areas/items.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 8-byte weapon sub-record of an item whose category kind is 0 or 5 (Item_GetWeaponRecord).

## Fields

| Offset | Field | Type | Conf | Meaning | Read by |
|---|---|---|---|---|---|
| <a id="range"></a>`0x0` | range | `uint8` | V | Attack reach of the direct and arc shapes (BattleRange_MarkWeaponReach seeds the unit's tile with range + 1 in g_BattleRangeMarks); not used by the strike (reach 1) and lunge (reach 2) shapes. Stock: guns 8, crossbows 4, bows 5, harps and books 3. | [BattleRange_MarkWeaponReach](../functions/BattleRange_MarkWeaponReach.md) |
| <a id="flags"></a>`0x1` | flags | `uint8` | V | Attack shape (BattleRange_MarkWeaponReach): 0x80 strike (4 adjacent tiles), else 0x40 lunge (2 tiles in straight lines), else 0x20 direct (distance 3..range, any height), else arc (bows: distance >= 3, height bonus). Bit 0x01 empties the second hand (UnitWork_ApplyStartingEquipment); bits 0x10 / 0x20 set AI record flags (sub_140316C90). 0x01: the weapon needs both hands (sub_140288788 at 0x140288828, Hands_IsTwoHandGrip); 0x04: a unit with Doublehand (+0x9A bit 0x02) may hold it in both (Formula_PhysMods at 0x140306E42); 0x08: it may be one of two weapons, needed on both (0x140288878); 0x02: it can be thrown (0x14030E8D6). | [BattleRange_MarkWeaponReach](../functions/BattleRange_MarkWeaponReach.md) |
| <a id="formula"></a>`0x2` | formula | `uint8` | I | Formula id. |  |
| <a id="byte3"></a>`0x3` | byte3 | `uint8` | V | Read by no function of the game (the current-action copy of the record has no reference to this byte); 0xFF in every stock row. |  |
| <a id="power"></a>`0x4` | power | `uint8` | V | Copied to the unit's right / left hand power. |  |
| <a id="evade"></a>`0x5` | evade | `uint8` | V | Copied to the unit's right / left hand evade. |  |
| <a id="element"></a>`0x6` | element | `uint8` | V | Element mask in the bits of ElementBits: every stock weapon named for an element carries that element's bit (Flame Rod 0x80 Fire, Thunder Rod 0x40, Ice Rod 0x20, Air Knife 0x10 Wind, Snowmelt Bomb 0x04 Water, Holy Lance 0x02 Holy); 17 stock weapons have one, none has two. |  |
| <a id="inflict"></a>`0x7` | inflict | `uint8` | I | Index of a 6-byte added-effect record (128 records). |  |

## Referenced by

- Described by tables: [ItemWeaponRecords](../tables/ItemWeaponRecords.md), [ItemWeaponRecordsHigh](../tables/ItemWeaponRecordsHigh.md)
- Observed behaviours: [AttackWeaponReach](../behaviors/AttackWeaponReach.md), [RecordBytesTheGameNeverReads](../behaviors/RecordBytesTheGameNeverReads.md)
- Resolves registries: [ElementBits](../registries/ElementBits.md)

## Notes

Detail and evidence: the function sheets linked from this page.

## Open questions

None recorded.
