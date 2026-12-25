# Ai_CheckRetreat

- **Address:** `0x14031F68C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Ai_CheckRetreat(void)`
- **Callers:** Ai_UnitTurnStep
- **Callees:** sub_140321704

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Decides, at the start of an AI turn, whether units in Critical or Toad of the acting unit's side may retreat.

## Behavior

- V: it counts the units that are not out (sub_140321704) by side (the side byte 0x141872EE0 + 16 x slot): those of the acting unit's side, how many of them have Toad or Critical (+0x63 & 3), and those of the other side.
- V: with more than one unit on the acting side and not all of them in Toad or Critical, byte_141872357 gets bit 0x40 (Ai_PlanStart then plans a unit in one of the two with sub_14038D65C), and byte_141873067 is 1 when the other side has exactly one unit left.
- V: otherwise the bit is cleared, and for a unit of a side other than 0 every unit of its side gets flag 0x08 in its AI flag byte (0x141872EDF + 16 x slot).
- V: skipped (bit cleared) when the unit's profile +7 has bit 0x08 or the unit has Doom (+0x65 & 1).

## Referenced by

- Observed behaviours: [HurtAiUnitsRetreat](../behaviors/HurtAiUnitsRetreat.md), [WhichAiUnitsRetreat](../behaviors/WhichAiUnitsRetreat.md)

## Notes

Name is ours.

## Open questions

? what the flag 0x08 of the AI flag byte does.
