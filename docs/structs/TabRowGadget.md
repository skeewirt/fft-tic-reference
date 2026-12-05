# TabRowGadget

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tab-row gadget filled from a UISubTab set: up to seven tab buttons, two push buttons and the title text.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="slots"></a>`0x10` | slots | `SubTabSlot[7]` | V | Seven 24-byte tab slots (node, title text, row +0x8, collision part). |
| <a id="tab_buttons"></a>`0xB8` | tab_buttons | `pointer[7]` | V | The tab nodes whose component kind is 6; GUITabButton_Select / Deselect work on them. |
| <a id="root_node"></a>`0xF0` | root_node | `pointer` | V | The node the tab buttons are found under. |
| <a id="title_text_part"></a>`0xF8` | title_text_part | `pointer` | V | The 'Text00' text part that shows the selected tab's title. |
| <a id="push_left"></a>`0x100` | push_left | `bytes[184]` | V | The 'PushLeft' button part (action 39); its node at +432. |
| <a id="push_right"></a>`0x1B8` | push_right | `bytes[184]` | V | The 'PushRight' button part (action 40); its node at +616. |
| <a id="radio_menu"></a>`0x270` | radio_menu | `UIGadgetFFTORadioButtonMenu` | V | The radio menu the tab nodes join. |
| <a id="forced_index"></a>`0x388` | forced_index | `int32` | V | Index the input jumps to when byte +912 is set (-1 after binding). |
| <a id="unknown_908"></a>`0x38C` | unknown_908 | `int32` | ? | -1 after binding; not read by the tab functions read here. |
| <a id="force_flag"></a>`0x390` | force_flag | `uint8` | V | Makes TabRow_OnInput use forced_index. |
| <a id="selected"></a>`0x39C` | selected | `int32` | V | The selected tab. |
| <a id="count"></a>`0x3A0` | count | `int8` | V | Number of tabs (at most 7). |

## Behavior

- V: action 39 steps to the previous tab and 40 to the next; a fresh press wraps around, a repeat stops at the ends (TabRow_OnInput).

## Referenced by

- Read by: [TabRow_OnInput](../functions/TabRow_OnInput.md)
- Written by: [TabRow_BindNodes](../functions/TabRow_BindNodes.md), [TabRow_SelectTab](../functions/TabRow_SelectTab.md)

## Notes

Names are ours; the class name of the gadget was not found.

## Open questions

None recorded.
