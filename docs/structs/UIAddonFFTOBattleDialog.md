# UIAddonFFTOBattleDialog

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle dialog add-on (constructor sub_14014CA6C): two confirm windows with their message text areas, used by battle and event code to ask questions.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>`0x0` | vtable | `pointer` | V | Vtable 0x140710030. |
| <a id="window_0"></a>`0x40` | window_0 | `UIGadgetFFTOConfirmWindow` | V | First confirm window (440 bytes), loaded by BattleDialog_SetDialog. |
| <a id="window_1"></a>`0x1F8` | window_1 | `UIGadgetFFTOConfirmWindow` | V | Second confirm window, loaded with UIDialog row 100 by BattleDialog_SetSecondDialog. |
| <a id="position_node"></a>`0x3B0` | position_node | `pointer` | V | Node whose 'Top' / 'Center' / 'Bottom' state sub_1401402BC plays. |
| <a id="gadgets"></a>`0x3D0` | gadgets | `bytes[352]` | V | Two 176-byte gadgets (constructed by sub_14028BB54). |
| <a id="text_area_0"></a>`0x540` | text_area_0 | `UIGadgetFFTOTextArea` | V | Message text of window 0 (text id at +1440). |
| <a id="text_area_1"></a>`0x5A8` | text_area_1 | `UIGadgetFFTOTextArea` | V | Message text of window 1 (text id at +1544). |
| <a id="parts"></a>`0x638` | parts | `bytes[312]` | V | Three 104-byte objects (constructed by sub_14028C1E0). |
| <a id="option_count"></a>`0x770` | option_count | `int32` | V | Number of options of the dialog shown (0 for row 100). |
| <a id="unknown_1908"></a>`0x774` | unknown_1908 | `uint8` | ? | Cleared by the constructor. |

## Behavior

- V: callers reach it at +160 of the panel owner *(qword_143CD9DA8 + 16) + 144.

## Referenced by

- Written by: [BattleDialog_SetDialog](../functions/BattleDialog_SetDialog.md), [BattleDialog_SetSecondDialog](../functions/BattleDialog_SetSecondDialog.md)

## Notes

Names are ours.

## Open questions

? what the two 176-byte gadgets and the three 104-byte objects are.
