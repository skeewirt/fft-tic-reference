# BattleAct_ActionUsesFormula30Group

- **Address:** `0x14020CABC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool BattleAct_ActionUsesFormula30Group(const uint8_t *obj)`
- **Callers:** BattleAct_Step, sub_14020CB0C
- **Callees:** AbilityAction_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

True when the scene object's unit has an action of command kind 0 or 6 whose formula is 30, 31 or 94.

## Behavior

- V: false when the object pointer is null; otherwise reads the unit record pointer at object +328 and, from the unit's action block, the command byte at unit +417 and the ability word at +418.
- V: it continues only when g_CommandKind of that command byte is 0 or 6; it then fetches the ability's action record (AbilityAction_GetRecord) and takes its formula byte (+8).
- V: true exactly when ((formula - 30) & 0xBE) is 0 and the formula is not 95, that is formula 30, 31 or 94 (the test is at 0x14020CAF8).

## State touched

- Calls: [AbilityAction_GetRecord](AbilityAction_GetRecord.md)

## Notes

Formula 31 is the Iaido-style formula and 95 re-dispatches to formula 30 in the formula dispatcher (their sheets). The name is ours (the database label is sub_14020CABC).

## Open questions

? what the callers do with the answer beyond choosing a message (sub_14020CB0C shows a banner when it is false and the command is not the plain attack).
