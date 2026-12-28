# SaveWork_UnpackToLive_Repair

- **Address:** `0x14021DE98`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `int64_t SaveWork_UnpackToLive_Repair(void)`
- **Callers:** sub_1402FB7C8 (call at 0x1402FB9EE, one caller)
- **Callees:** EventVar_Write, Skillset_GetAbility, sub_1400FF6B8, sub_1401009E8, sub_1401E8C9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

(I) A second unpack variant that copies the work copy to the live arrays and re-derives the ability flags from the JobTable and the skillset table.

## Behavior

- I (decompile): reads `g_JobTable[49 * job]` and calls Skillset_GetAbility while copying.
- V: one caller; Skillset_GetAbility is in the callee list, which supports the skillset-based ability repair. The caller is the scene setup of a new game (below).
- V (2026-12-05): for each of the 50 live save records (the count is set to 50 at 0x14021DED7; an earlier reading said 54), after its 600 bytes are copied from the work area: a record whose marker (+0) is 1..3 gets marker 1 (and +2 too when it was 1..3), byte +7 becomes job 1's skillset (JobTable row 1 byte 0) when it held the skillset of job 1, 2 or 3, and abilities 151, 153 and 154 are carried from the old marker's set to marker 1's set through job group 0 (+50): for each slot 0..23 of the old set holding one of them the slot's learned bit becomes that ability's flag (the last such slot wins), is written to +51 (bit 13, 14 or 15 of the group base: 151 = 0x04, 153 = 0x02, 154 = 0x01, through sub_1401E8C9C) and the slot is cleared; then each slot 0..23 of marker 1's set holding one takes its flag.
- V: sub_1401E8C9C(base, slot, value) sets (value 1) or clears bit 7 - slot % 8 of byte base + slot / 8, with no range check; only this function and Unit_ApplySpawnRecord call it.
- V (2026-12-27): its use is New Game+: at the first scene setup of a new game, when the dword at g_GlobalWork+0x80 is not -1, that save is loaded into g_SaveWorkCurrent and this function runs (ScenarioSetup_ApplyRecord).
- V (2026-12-27): after the records it copies from the save the inventory counts (+33704, 261 bytes), the sort tables (+36974 on), the chosen character skin (word 19398), the system bonus and the situation flags 0x19, 0x1A, 0x1B (+38057..+38059), keeps the item new marks, sets flag 0x13, clears flag 0x0F and writes the gil (event variable 44, save dword +34532).

## State touched

- Calls: [EventVar_Write](EventVar_Write.md), [Skillset_GetAbility](Skillset_GetAbility.md)

## Referenced by

- Called by: [ScenarioSetup_ApplyRecord](ScenarioSetup_ApplyRecord.md)
- Observed behaviours: [LearnedAbilityBitFollowsTheSlot](../behaviors/LearnedAbilityBitFollowsTheSlot.md)
- Reads tables: [JobTable](../tables/JobTable.md)

## Notes

Each address was re-checked against the decompile.

## Open questions

None on the load path: it is New Game+ (see Behavior).
