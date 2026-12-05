# ChronicleCharaList_GetNodeName

- **Address:** `0x1401E5A10`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *ChronicleCharaList_GetNodeName(int key1, int key2)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the chart node name (the row's node_name string, +0x14) of a pair.

## Behavior

- V: returns the +0x14 string of the pair's row.

## Referenced by

- Called by: [ChronicleCharaList_PlayNodeState](ChronicleCharaList_PlayNodeState.md), [ChronicleCharaList_ResetNodeStates](ChronicleCharaList_ResetNodeStates.md), [ChronicleCharaList_ZoomChart](ChronicleCharaList_ZoomChart.md)

## Open questions

None recorded.
