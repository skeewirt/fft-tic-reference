# Ai_TicksToUnitTurn

- **Address:** `0x14038E2AC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int32_t Ai_TicksToUnitTurn(const uint8_t *unit)`
- **Callers:** sub_14031F464, sub_14031FD40, sub_14038B34C (3 sites), sub_14038BB1C, sub_14038BB68, sub_14038E07C
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

How many CT ticks pass until a unit has its turn, as the battle AI counts it. The AI uses it to tell whether a status is still there when the unit acts.

## Behavior

- V: returns 0x7FFFFFFF (never) when the Speed total (+0x40) is 0, when the unit is a crystal (+0x61 bit 0x40), stone (+0x62 bit 0x80) or a chest (+0x62 bit 0x01), or when byte +7 of the unit's AI profile (g_AiUnitProfiles, by the slot byte +1) has bit 0x20.
- V: a unit under Stop (+0x64 bit 0x02) starts at the time Stop has left (+0x6C), every other unit at 0.
- V: with CT (+0x41) below 100 it adds (100 - CT) / Speed, rounded up.
- V: unless the unit is KO'd (+0x61 bit 0x20), a sleeping unit (+0x65 bit 0x10) gets at least the time Sleep has left (+0x71).
- V: Haste and Slow are not looked at.

## State touched

- Reads: [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md)

## Notes

Source: exe code read 2026-12-26. A small function without an entry in the exe's unwind table; read whole.

## Open questions

? what bit 0x20 of the AI profile's byte +7 stands for.
