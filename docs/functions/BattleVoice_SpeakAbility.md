# BattleVoice_SpeakAbility

- **Address:** `0x1401ED708`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleVoice_SpeakAbility(void *controller, void *request)`
- **Callers:** (none direct: data references 0x140713F98 and 0x143D36BC8, a vtable)
- **Callees:** BattleVoice_SpeakAbilityPhase, BattleVoice_SpeakSwapped, BattleVoice_UsesRows2And3, NxdEntry_GetRow, NxdRegistry_Find, NxdTable_GetRowById, sub_1401ED9A8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Battle voice object method that picks which of an ability's voice lines to speak and passes it on.

## Behavior

- V: Ability row of request +4: battle_voices count (+40) 0 -> silent; 1 -> element 0; 2 or more: request +8 != 0 -> BattleVoice_SpeakAbilityPhase; else with no target list, or element 0 not in {9, 11}, the line comes from BattleVoice_PickAbilityLineByVoiceSet; when the targets all are the user (target byte == unit +444) -> element 0; otherwise element 1.
- V: the chosen BattleVoice key: BattleVoice_UsesRows2And3 (table 183 byte +41) -> BattleVoice_SpeakSwapped; else vtable +40, then +24 when +40 answers 0.

## State touched

- Calls: [BattleVoice_SpeakAbilityPhase](BattleVoice_SpeakAbilityPhase.md), [BattleVoice_SpeakSwapped](BattleVoice_SpeakSwapped.md), [BattleVoice_UsesRows2And3](BattleVoice_UsesRows2And3.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)

## Notes

Reads the Ability column battle_voices (a list of voice line keys). The vtable it belongs to was not identified.

## Open questions

None recorded.
