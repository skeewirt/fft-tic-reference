# FadeLayerRequesterMasks

- **Kind:** observed behaviour
- **Scope:** engine (g_GameUIManager fade layers)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [FadeLayer_Request](../functions/FadeLayer_Request.md), [FadeLayer_SetLevel](../functions/FadeLayer_SetLevel.md), [UIState_BeginTransition](../functions/UIState_BeginTransition.md), [UIState_EndTransition](../functions/UIState_EndTransition.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The game UI manager keeps, per fade layer, a mask of who holds the layer, so a screen fade is started by the first holder and kept until the last one lets go.

## Behavior

- V: three layers (agent 0 +64 / +72 / +80; sub_1400E4034 scans exactly three); per layer a requester mask at g_GameUIManager +168 + 4 x layer and a second mask at +180 + 4 x layer; requesters are bits 0..5.
- V: FadeLayer_Request animates the layer only when its mask was empty, then sets the requester's bit; FadeLayer_SetLevel sets or clears the bit and redraws the layer at once, setting it to level 0 only when no requester is left.
- V: both clear the word +192 and store the last layer at +196.
- V: UIState_BeginTransition is requester 1.
- I: the release (sub_1401163C4) clears the bit and fades the layer back when the mask becomes empty; its byte +193 = 1 marks that fade.

## Open questions

? what the second mask (+180) means beyond being cleared with the first.
