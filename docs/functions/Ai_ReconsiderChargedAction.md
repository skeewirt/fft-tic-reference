# Ai_ReconsiderChargedAction

- **Address:** `0x140320C4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_ReconsiderChargedAction()`
- **Callers:** sub_140320E18, sub_14038CA28, sub_14038CEC4, sub_14038D65C
- **Callees:** Battle_AITurnRun, sub_1403218BC, sub_140388E54, sub_14038A410

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

For a unit of the AI that is charging: is what it could do now worth more than going on?

## Behavior

- V: for a unit with a charge counter (+0x18D) it plays the turn out twice in the AI's trials, once with the pending action kept and once with it dropped (status bits 0x09 of the first status byte and the counter cleared, 0x140320D64), and compares.
- V: abilities 0x56 to 0x63, the songs and dances, skip the comparison (0x140320CED): a performer is taken as free to act, and the performance it would lose counts for nothing.

## State touched

- Calls: [Battle_AITurnRun](Battle_AITurnRun.md)

## Notes

Was sub_140320C4C.

## Open questions

None recorded.
