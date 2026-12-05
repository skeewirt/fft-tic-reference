# UIAddonFFTOBraveStoryWorldSituation

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Chronicle world-situation screen: the chart fields that the character list and the chart zoom use.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="list_interface_vtable"></a>`0x30` | list_interface_vtable | `pointer` | V | Vtable 0x14070E6A0 of the list callbacks (slot 4 sub_140176484, slot 5 ChronicleCharaList_PlayNodeState, slot 7 ChronicleCharaList_FillCell); these functions receive this address, so their offsets are 48 lower than the screen's. |
| <a id="list_node"></a>`0xB8` | list_node | `pointer` | V | Node of the list ('ShowList' / 'HideList'). |
| <a id="chart_node"></a>`0xC0` | chart_node | `pointer` | V | Chart node; each character's chart node is found under it by the pair's node name. |
| <a id="panel_node"></a>`0xD8` | panel_node | `pointer` | V | Node with the 'Show' / 'Hide' states of the list panel. |
| <a id="ui_node"></a>`0xE8` | ui_node | `pointer` | V | Node with 'ShowUI' / 'HideUI', hidden while the chart is zoomed in. |
| <a id="zoom_node_a"></a>`0xF0` | zoom_node_a | `pointer` | V | Node the zoom step scales and places (sub_140179F60, sub_14017A154). |
| <a id="zoom_node_b"></a>`0xF8` | zoom_node_b | `pointer` | V | Second node the zoom step scales and places; half its size (+64 / +68), plus 20 in y, is the pan centre +11276. |
| <a id="list_gadget"></a>`0x170` | list_gadget | `UIListGadget` | V | The list gadget of the characters. |
| <a id="pair_count"></a>`0xA58` | pair_count | `uint64` | V | Number of (key1, key2) pairs in the current list (at most 20). |
| <a id="pairs"></a>`0xA60` | pairs | `uint64[20]` | V | The pairs, filled by ChronicleCharaList_BuildForPeriod. |
| <a id="zoom_pan"></a>`0x2BE0` | zoom_pan | `float[2]` | V | Current pan, clamped to +-500 x +-150 (sub_14017A154). |
| <a id="zoom_scale"></a>`0x2BE8` | zoom_scale | `float` | V | Current scale of the two zoom nodes (sub_140179F60). |
| <a id="list_shown"></a>`0x2BED` | list_shown | `uint8` | V | Whether the list is shown (sub_140176AFC). |
| <a id="remembered_pair"></a>`0x2BF4` | remembered_pair | `uint64` | V | The pair under the cursor before a rebuild; the cursor returns to it. |
| <a id="zoom_time"></a>`0x2BFC` | zoom_time | `float` | V | Set to 0.3 by ChronicleCharaList_ZoomChart; counted down by the frame time in sub_140179F60. |
| <a id="zoomed_in"></a>`0x2C00` | zoomed_in | `uint8` | V | ChronicleCharaList_ZoomChart's flag. |
| <a id="zoom_target"></a>`0x2C04` | zoom_target | `float[2]` | V | Centre of the first character's chart part when zooming in; minus +11232 / +11236 when zooming out. |
| <a id="zoom_pan_centre"></a>`0x2C0C` | zoom_pan_centre | `float[2]` | V | Half the size of the node at +248, plus 20 in y; the pan is clamped around it. |

## Behavior

- V: ChronicleCharaList_PlayNodeState and ChronicleCharaList_ResetNodeStates walk the same pairs and the same chart node: the first plays 'Select' on the selected index and 'Default' on the others, the second puts every node back to 'Default'.

## Referenced by

- Read by: [ChronicleCharaList_ResetNodeStates](../functions/ChronicleCharaList_ResetNodeStates.md)
- Written by: [ChronicleCharaList_ZoomChart](../functions/ChronicleCharaList_ZoomChart.md)

## Notes

Names are ours. Only the fields these functions use are listed.

## Open questions

? the easing sub_1400FDC48 computes for the scale.
