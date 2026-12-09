# BattleCommandKindScreenCodes

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [BattleMenu_ConfirmRow](../functions/BattleMenu_ConfirmRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The screen code offset BattleMenu_ConfirmRow adds to 0x1000 per command kind (exe.battle.menu_row_screen_code): the index is the command kind 0..15.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="kind 0"></a>0 | `kind 0` |  | V | 5 |
| <a id="kind 1"></a>1 | `kind 1` |  | V | 5 |
| <a id="kind 2"></a>2 | `kind 2` |  | V | 5 |
| <a id="kind 3"></a>3 | `kind 3` |  | V | 6 |
| <a id="kind 4"></a>4 | `kind 4` |  | V | 36 |
| <a id="kinds 5..13"></a>5 | `kinds 5..13` |  | V | 5 each |
| <a id="kind 14"></a>14 | `kind 14` |  | V | 16 |
| <a id="kind 15"></a>15 | `kind 15` |  | V | 16 |

## Behavior

- V: the reader is BattleMenu_ConfirmRow only (0x140237BDD: a byte from the table, plus 0x1000). The caller (the command picker) passes the command kind from g_BattleCommandKinds (0x14184A9A8 + cursor) and the gate from 0x14184A9A0 + cursor; Unit_ListBattleCommands writes both as kind = command kind & 0xF.
- V: with the gate set: Unit_GetActionGateState == 2 gives 0x1003; unit +0x63 bit 1 gives 0x1007; raw command byte 20 (g_BattleCommandBytes 0x140D40838 + cursor) with kind 2 and word_14080992A == 1 gives 0x100C; otherwise 0x1000 + table[kind]. The code goes to the scene task sub_14023286C (+3108 of the menu block).
- V: so rows 16..23 of the table (16, 0, 0, 0, 240, 0, 0, 0) are never read.

## Open questions

None recorded.
