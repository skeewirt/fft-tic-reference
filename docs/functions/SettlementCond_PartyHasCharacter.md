# SettlementCond_PartyHasCharacter

- **Address:** `0x140344134`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_PartyHasCharacter(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 4: the entry fails unless a character is in the party.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: it fails unless some used save record (g_UnitSaveData, 54 x 600) has byte +0 == word 0, or its dword +560 has low byte word 0 with +561 == 0, +286 == 0 and (in one language branch) +2 != 0x82.

## Referenced by

- Observed behaviours: [NameNumberReaders](../behaviors/NameNumberReaders.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)

## Open questions

None recorded.
