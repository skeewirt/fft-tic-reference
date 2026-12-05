# BattleTurn_BuildStartVoice

- **Address:** `0x140205498`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleTurn_BuildStartVoice(int *request)`
- **Callers:** Battle_CommandTask (when g_BattleTurnResult == 256, the turn start, with an empty request)
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the voice request of a unit's turn start; returns 0 when there is to be no voice.

## Behavior

- V: returns 0 when the battle state is 52 and the EventId row of the loaded event (dword_140782A94) has +0x2B (no_turn_voice) == 1, or when the acting unit's +97 has bit 0x08 or 0x04.
- V: otherwise request +0 = 27 (+99 bit 0 set), 36 (g_BattleTurnResult 512 and g_BattleTurnPhase 14) or 26, and returns 1.
- V: 26, 27 and 36 are BattleVoice row keys.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_LoadedEventNumber](../globals/g_LoadedEventNumber.md)

## Referenced by

- Observed behaviours: [EventIdFlagColumns](../behaviors/EventIdFlagColumns.md)

## Notes

The caller then hands the request to the unit's voice controller when its +128 is non-zero. The controller is BattleControl + 689112 + 136 x slot + 16, a ffto::Game::Battle::CharacterBattleVoiceController: the BattleControl constructor sub_1401E9D18 builds 21 of them downward from +0xA8F00 with the vtable 0x140713F68. Its slot +0x20 is sub_1401ED45C (request +8 == 2: an HP-based line 15 / 16 / 17; otherwise sub_1401ECBBC), and sub_1401ECBBC speaks a non-zero line with BattleVoice_Speak (slot +0x18) unless BattleVoice_IsSuppressed (slot +0x28) refuses.

## Open questions

? what battle state 52 is (CharaRenderer_Update tests it together with 58 and 59).
