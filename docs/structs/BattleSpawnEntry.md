# BattleSpawnEntry

- **Kind:** structure
- **Area:** [Unit data](../areas/unit-data.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One 40-byte entry of a scripted battle's entry block: the description of one unit to build. The OverrideEntryData row of the same index overwrites several of its fields in place before the units are built.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="marker"></a>`0x0` | marker | `uint8` | V | Look / unit marker; 0 = no unit. Becomes work +0 (Battle_PlaceEntryUnits, Unit_ApplySpawnRecord). |
| <a id="flags"></a>`0x1` | flags | `uint8` | V | Bit 3 = build from the guest save record (50..53) with the same marker; bits 0x11 are kept into work +6 on that path; bit 5 = no generic job levels (UnitWork_InitFromSpawnRecord); bits 6 and 7 clear two job level nibbles. |
| <a id="name_byte"></a>`0x2` | name_byte | `uint8` | V | Name byte; becomes work +508 and is replaced by the OverrideEntryData chara_name column when that is set. |
| <a id="level"></a>`0x3` | level | `uint8` | V | 1..99 as given; 100..253 = relative to the highest party level; 0 or 0xFE = random below it (Unit_ApplySpawnRecord). |
| <a id="birth_month"></a>`0x4` | birth_month | `uint8` | V | Birthday month; out of range = random day. |
| <a id="birth_day"></a>`0x5` | birth_day | `uint8` | V | Birthday day; out of range = random day. |
| <a id="brave"></a>`0x6` | brave | `uint8` | V | Brave; above 100 = 45 + random 0..29. |
| <a id="faith"></a>`0x7` | faith | `uint8` | V | Faith; above 100 = 45 + random 0..29. |
| <a id="leveled_job"></a>`0x8` | leveled_job | `uint8` | V | Generic job index (0..19) whose level byte 9 sets; 20 or above sets none; ignored when flags bit 5 is set (UnitWork_InitFromSpawnRecord). |
| <a id="leveled_job_level"></a>`0x9` | leveled_job_level | `uint8` | V | Low nibble: the level given to that job; then every level nibble is OR-ed with the JobNeedLevel row of that job and raised to at least 1 (UnitWork_InitFromSpawnRecord). |
| <a id="job"></a>`0xA` | job | `uint8` | V | Job id (one byte); copied to work +3 by UnitWork_InitFromSpawnRecord; job 0x97 forces zodiac 0xC. |
| <a id="secondary_skillset"></a>`0xB` | secondary_skillset | `uint8` | V | Secondary skillset, copied to work +19; 0xFE = the skillset of a random unlocked job (Unit_PickUnlockedJobAtRandom), none when that equals the primary (UnitWork_InitFromSpawnRecord). |
| <a id="reaction"></a>`0xC` | reaction | `uint16` | V | Equipped reaction ability: Unit_InitAbilitiesFromJob passes it to Unit_BuildRsmAbilityList (work +20) and, when below 0x1FE, puts it in the starting ability list. |
| <a id="support"></a>`0xE` | support | `uint16` | V | Equipped support ability, the same way (work +22). |
| <a id="movement"></a>`0x10` | movement | `uint16` | V | Equipped movement ability, the same way (work +24). |
| <a id="head"></a>`0x12` | head | `uint8` | V | Starting head item id; 0xFF = empty, 0xFE = default pick (UnitWork_ApplyStartingEquipment). |
| <a id="body"></a>`0x13` | body | `uint8` | V | Starting body item id; same markers. |
| <a id="accessory"></a>`0x14` | accessory | `uint8` | V | Starting accessory item id; same markers. |
| <a id="first_hand"></a>`0x15` | first_hand | `uint8` | V | Starting item of the first hand; same markers. |
| <a id="second_hand"></a>`0x16` | second_hand | `uint8` | V | Starting item of the second hand; same markers. |
| <a id="group"></a>`0x17` | group | `uint8` | V | A group number, copied to work +4 (Unit_ApplySpawnRecord): battle condition 37 compares it with its first word (BattleEventCond_Eval: any drawn unit with this number on the tile). The stock entries give 0 to 4. |
| <a id="side_presence"></a>`0x18` | side_presence | `uint8` | V | Copied to work +5 and work +494: bits 0x30 = side, bits 0xC0 = presence at battle start (see Battle_PlaceEntryUnits). Counted in the stock entry files (224..227, 892; 2026-12-09): 1,279 units on side 0 and 4,437 on side 1, none on side 2 or 3. Bit 0x04 is set on 298 stock entries (88 on side 0, 210 on side 1; 246 of them named story units such as Delita and Argath as guests, Wiegraf and Belias as enemies; it marks a protected story unit: see the UnitWorkRecord field +0x05). Boco (name byte 118) has three entries: Windflat Mill (key 400) 0x94, Araguay Woods (key 404) 0x84, Monastery Vaults fifth level (key 566) 0x90. |
| <a id="tile_x"></a>`0x19` | tile_x | `uint8` | V | Starting tile x, copied to work +79 (Battle_PlaceEntryUnits). |
| <a id="tile_y"></a>`0x1A` | tile_y | `uint8` | V | Starting tile y, copied to work +80. |
| <a id="layer_facing"></a>`0x1B` | layer_facing | `uint8` | V | Bit 7 = the tile's upper height layer, low bits = facing; merged into work +81 (Battle_PlaceEntryUnits). |
| <a id="exp"></a>`0x1C` | exp | `uint8` | V | Starting EXP, work +40; above 99 = random 0..99 (Unit_ApplySpawnRecord). |
| <a id="primary_skillset"></a>`0x1D` | primary_skillset | `uint8` | V | Primary skillset, work +18, when 1..254; else the job's own (UnitWork_InitFromSpawnRecord, Unit_InitAbilitiesFromJob). |
| <a id="spoils_item"></a>`0x1E` | spoils_item | `uint8` | V | Item the party gets when the battle is won (work +404 as a word; 0 = none): see the behaviour EntryUnitsCarryVictorySpoils. |
| <a id="spoils_gil"></a>`0x1F` | spoils_gil | `uint8` | V | Gil in hundreds paid when the battle is won (work +406). |
| <a id="unit_id"></a>`0x20` | unit_id | `uint8` | V | The unit's id in the battle: work +401 when not 0xFF (else a running counter from 0xFE) (Battle_PlaceEntryUnits); byte +36 of another entry names a unit by it. |
| <a id="ai_tile_x"></a>`0x21` | ai_tile_x | `uint8` | V | Work +407; copied to byte 0 of the unit's AI profile (Ai_BuildUnitProfile). I: a tile x (packed with +34 and bit 7 of +35 as x / y / layer, the way the unit's own tile is). |
| <a id="ai_tile_y"></a>`0x22` | ai_tile_y | `uint8` | V | Work +408; byte 2 of the AI profile. I: the tile y. |
| <a id="ai_order"></a>`0x23` | ai_order | `uint8` | V | Work +409; byte 4 of the AI profile, and its bit 7 is byte 1 (I: the tile's layer). Bit 0x08 = an order is set; with it, 0x40 = the target is the unit whose id (+32) equals byte +36 (the order is dropped when none is on the field) and 0x10 = that unit becomes work +493 and the unit's AI mode is 12 (target on the other side) or 14 (same side); bits 0x01 / 0x02 / 0x04 gate three AI action kinds (2, 8, 13) in sub_14038D1EC. |
| <a id="ai_target_unit"></a>`0x24` | ai_target_unit | `uint8` | V | Work +410; byte 5 of the AI profile: a unit id (see +32), replaced by that unit's table index once found (Ai_BuildUnitProfile). |
| <a id="ai_byte_37"></a>`0x25` | ai_byte_37 | `uint8` | V | Work +411; byte 6 of the AI profile (read by Ai_SurveyTargets; not decoded). |
| <a id="ai_flags_38"></a>`0x26` | ai_flags_38 | `uint8` | V | Work +412; byte 7 of the AI profile: with order bit 0x08, bit 0x04 sets the AI mode 17; read by many AI functions (not decoded). |
| <a id="ai_byte_39"></a>`0x27` | ai_byte_39 | `uint8` | V | Work +413; byte 8 of the AI profile (read by many AI functions; not decoded). |

## Behavior

- V: OverrideEntry_FillUnitEntry writes level, brave, faith, the guest-record bit, the five item bytes and the presence bits from the OverrideEntryData row (columns level, brave, faith, from_guest_record, head, body, accessory, right_hand, left_hand, presence).
- V: Battle_PlaceEntryUnits reads the bytes +25..+27, +30 and +31 back after the build into work +79..+81, +404 (a word) and +406; Unit_ApplySpawnRecord copies +33..+39 into work +407..+413, which Ai_BuildUnitProfile copies into the AI profile.

## Referenced by

- Observed behaviours: [EntryUnitsCarryVictorySpoils](../behaviors/EntryUnitsCarryVictorySpoils.md)

## Notes

The entries come from the battle entry files (BattleEntry_LoadFile, behaviour BattleEntryDataIsFiveFilesByKey). Detail and evidence: the function sheets Unit_ApplySpawnRecord, UnitWork_InitFromSpawnRecord, Unit_InitAbilitiesFromJob, OverrideEntry_FillUnitEntry, Battle_PlaceEntryUnits, BattleSpoils_Collect and Ai_BuildUnitProfile.

## Open questions

? other readers of +23 (work +4); ? the AI profile bytes 6..8 (+37..+39) and the AI modes 12, 14 and 17.
