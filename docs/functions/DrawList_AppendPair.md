# DrawList_AppendPair

- **Address:** `0x1403CA7D0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void DrawList_AppendPair(DrawBuilder *builder, int length)`
- **Callers:** GameTasks_RunFrameSteps, HdLayer_BuildPrimRecord (0x140417BCB, 0x1404186E9), HdLayer_FrameUpdate, HdQuad_CopyFromDrawQuad, sub_140255DB0, sub_14025CE60, sub_14025D00C and others
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Appends one (data offset, length) pair to the draw builder's pair array and advances the running data offset.

## Behavior

- V: does nothing when the builder's record count (dword +0) has reached its capacity (dword +8).
- V: the pair array is at builder +32: pair n holds the running offset (dword +40 of the builder) and the length; the record count grows by one, the running offset by the length and the next pair's offset is written ahead.
- V (2026-12-26): the callers write the record and its vertices before they call it. At a full list the refused record has therefore been written one place past the end, each time.

## Notes

Name is ours (IDB: sub_1403CA7D0). HdLayer_BuildPrimRecord calls it with length 1 after filling a record (the layer-state separator record has kind 7).

## Open questions

None recorded.
