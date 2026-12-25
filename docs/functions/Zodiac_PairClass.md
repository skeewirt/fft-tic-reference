# Zodiac_PairClass

- **Address:** `0x140305264`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Zodiac_PairClass(uint8 *a, uint8 *b)`
- **Callers:** BattleTask_ActorForecastPanel, MessageWindow_OpenMode1
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The zodiac class of two units for the preview, stored in dword 0x14186AFFC.

## Behavior

- V: 0 when either pointer is null or either sign (top nibble of the word +8) is 12.
- V: else the class from the byte table 0x140682F20 at |sign a - sign b|; class 3 becomes 5, or 1 when either unit has +6 bit 0x20 (a monster): the same rule as Formula_Zodiac.
- V: the result goes to dword 0x14186AFFC, which Battle_UnitStatusFillAlt and sub_1402DF374 pass to BattleUI_SetZodiacPercent.

## Referenced by

- Called by: [BattleTask_ActorForecastPanel](BattleTask_ActorForecastPanel.md), [MessageWindow_OpenMode1](MessageWindow_OpenMode1.md)
- Observed behaviours: [TheForecastAsksWithTheActingUnitFirst](../behaviors/TheForecastAsksWithTheActingUnitFirst.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140305264.

## Open questions

None recorded.
