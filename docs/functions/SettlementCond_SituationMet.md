# SettlementCond_SituationMet

- **Address:** `0x1403448D4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_SituationMet(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** UserSituation_IsMet

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 41: the entry fails unless a UserSituation key is met.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: UserSituation_IsMet(word 0) false -> the test fails.

## State touched

- Calls: [UserSituation_IsMet](UserSituation_IsMet.md)

## Open questions

None recorded.
