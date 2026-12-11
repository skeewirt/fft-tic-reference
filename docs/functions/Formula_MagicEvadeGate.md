# Formula_MagicEvadeGate

- **Address:** `0x140306D70`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `uint32_t Formula_MagicEvadeGate(void)`
- **Callers:** Formula_08_BlackMagickSummonDamage, Formula_09_Gravity, Formula_10_FaithBasedStatus, Formula_14_DeathInstantKill, Formula_15_MPDrainMagical, and 17 more
- **Callees:** Item_GetAccessoryRecord, Item_GetRecord, Item_GetShieldRecord, Formula_AdjustHitForTargetFlag, Formula_AdjustEvadeForTargetStatus, Formula_EvadeRoll

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The magic evade step of the formulas: loads the target's magic evade from its accessory and its two shields, applies the modifiers, rolls them, and answers whether the action was evaded.

## Behavior

- V: It writes 100 to 0x1407B077F and zeroes the dword at 0x1407B0781 at the top.
- V: The target's (g_BattleActingUnit) +6 & 0x20 skips the item reads; otherwise it copies byte +1 of the records for the item ids at +0x1E, +0x22 and +0x26 into 0x1407B0781, 0x1407B0782 and 0x1407B0783 (the per-slot accessor is chosen by the item's flag bits 8 and 0x40).
- V: It applies the same +0x63 & 0x10 zeroing of the dword at 0x1407B0781 as the physical setup.
- V: It calls Formula_AdjustHitForTargetFlag, Formula_AdjustEvadeForTargetStatus and Formula_EvadeRoll, then returns (byte == 0) like its physical twin.
- V: Twenty-two callers, all magic formulas (Black Magick, Gravity, Faith status, Death, the drains, Iaido, Geomancy and others).
- V: this is the magic gate of the formula blocks (proposed name Formula_MagicGate): the baseline byte is set to 100, only the accessory and the two shield evade bytes are filled (the dword at 0x1407B0781 is zeroed first, so the fourth evade byte stays 0), then Formula_EvadeRoll runs; it returns 1 when R+0 is 0, else 0.
- V: the accessory is read when item record byte +3 has bit 0x08, a shield when its record byte +3 has bit 0x40; 23 formula functions call it directly.
- V (2026-12-11): renamed from Formula_MagicEvadeGate. The unit whose +0x06, +0x1E, +0x22 and +0x26 are read is g_BattleActingUnit, the target; the +0x63 & 0x10 test is on g_BattleCasterUnit.
- V: the magic evade bytes are byte +1 of the accessory record (Item_GetAccessoryRecord) and of each shield record (Item_GetShieldRecord); there is no side rule and no job byte.

## State touched

- Calls: [Item_GetAccessoryRecord](Item_GetAccessoryRecord.md), [Item_GetRecord](Item_GetRecord.md), [Item_GetShieldRecord](Item_GetShieldRecord.md), [Formula_AdjustHitForTargetFlag](Formula_AdjustHitForTargetFlag.md), [Formula_AdjustEvadeForTargetStatus](Formula_AdjustEvadeForTargetStatus.md), [Formula_EvadeRoll](Formula_EvadeRoll.md)

## Notes

I: the pair Formula_PhysicalEvadeGate / Formula_MagicEvadeGate is the physical and magical split of one setup step; the field offsets differ by the record each hand type reads.

## Open questions

None recorded.
