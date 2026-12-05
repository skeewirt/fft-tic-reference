# HdLayer_FrameUpdate

- **Address:** `0x140257B18`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void HdLayer_FrameUpdate(void **scene)`
- **Callers:** SceneLoop_Run, SceneLoop_RunAlt, sub_140210AF0 and 10 more
- **Callees:** sub_140418728, sub_14041880C, sub_1403CA810, sub_1403CA7D0, sub_14025B1C4, sub_140260150

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame step of the battle HD layer: refreshes it, builds the frame's draw primitives and recomputes the 14 draw-mode-variant depth biases.

## Behavior

- V: unless dword_142FF9DD8 is 2 it refreshes the layer (sub_140418728, sub_14041880C), flushes a pending draw-list state record, and builds the frame's primitives (sub_14025B1C4).
- V: then sets the bias scale at renderer +148052 to 1.0 and, for the 14 variant entries of 24 bytes at renderer +147716, writes entry +0 = entry +4 x that scale. DrawList_Submit reads entry +0 as the depth bias of a batch of that variant.
- V (seen live 2026-12-05, Ifrit): while the effect played, entry 9's +4 (renderer +147936, written by EffectNxd_LoadRow from the effect's RefinedVFXTexture depth_bias row) read -240.0 here; 0.0 before and after.

## Notes

Name is ours (was sub_140257B18).

## Open questions

None recorded.
