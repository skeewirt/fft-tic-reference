# AbilityCard_FillRow

- **Address:** `0x1400FBA58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void AbilityCard_FillRow(void *row, int abilityKey, uint8_t kind)`
- **Callers:** BattleCommand_BuildScreen and sub_14022F868 (4 calls each), JobChangeAddon_OnListEvent, StatusPanel_ShowSlotDetail and others
- **Callees:** AbilityRow_FillFromKey, Ability_GetAuxRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills an ability's 88-byte display row for its detail card (the help card beside the battle list, the job screens): the name part from the key, then the MP cost and the charge figures from the ability's auxiliary record.

## Behavior

- V: AbilityRow_FillFromKey fills the name part from the key {id, kind}; the kind byte goes to row +0xB8.
- V: Ability_GetAuxRecord of the id: the MP cost is the record's byte +13, stored in row +0xB0 (read at 0x1400FBABC); from a non-zero charge byte +12 it stores (99 + time & 0x7F) / (time & 0x7F) in row +0xB4.
- V: the card's MP is the ability's own figure: it knows no unit, so it does not apply Half of MP (seen live 2026-12-11: the card showed the record's figure while the list row showed the unit's).

## State touched

- Calls: [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md), [Ability_GetAuxRecord](Ability_GetAuxRecord.md)

## Referenced by

- Called by: [EquipAbilityList_ShowEntryDetail](EquipAbilityList_ShowEntryDetail.md)

## Notes

Named 2026-12-11 (before: sub_1400FBA58; the name is ours).

## Open questions

None recorded.
