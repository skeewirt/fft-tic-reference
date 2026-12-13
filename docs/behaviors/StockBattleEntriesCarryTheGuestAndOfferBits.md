# StockBattleEntriesCarryTheGuestAndOfferBits

- **Kind:** observed behaviour
- **Scope:** engine data (stock battle entries)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md), [OverrideEntry_FillUnitEntry](../functions/OverrideEntry_FillUnitEntry.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

In the stock entry files, 60 entries carry the guest bit 0x01 (all with a story byte below 0x80, or 162 / 163) and 69 the offer bit 0x10; the generic and monster entries that carry 0x10 never carry 0x01. The entry data table can replace the character byte (column sprite_shape) and set bit 0x08, but no column sets 0x10 or 0x01.

## Behavior

- M (5,716 entries with a unit in the five entry files): bit 0x01 with 0x10 on 26 story entries plus 162 and 163 once each; 0x01 without 0x10 on 32 story entries; 0x10 without 0x01 on 14 story entries, 2 leader entries, 162 and 163 once each, 6 of byte 0x80, 5 of 0x81 and 12 of 0x82.
- M: the guest bit is carried by the bytes 4, 7, 12, 13, 15, 22, 23, 25, 26, 30, 31, 33, 34, 41, 42, 48, 50, 52, 72, 162 and 163, half of them (30 of 60) with bit 0x08 as well (built from the guest record); 35 entry keys hold a guest and 38 an offered unit.
- V: OverrideEntry_FillUnitEntry writes a non-zero sprite_shape into the entry's byte +0 and the from_guest_record column into bit 0x08 of +1; no other column writes +1.
- M (the table's field census): four stock rows set sprite_shape (12, 2, 48, 25); all others keep the entry's byte.

## Open questions

None recorded.
