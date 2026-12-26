# ResultLabel_AnimateScale

- **Address:** `0x140268880`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long ResultLabel_AnimateScale(void *label, short *pos)`
- **Callers:** SceneObjects_DrawAll
- **Callees:** ResultLabel_ShowNext, sub_140268350, ClutFade_SetTarget, sub_140261C54, sub_1400D5800

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One frame of a battle result label over a unit: grows its three sprite parts along the scale curves, places them, fades the label out at frame 50 and ends it after frame 60.

## Behavior

- V: the label object holds the kind word +834 (low 9 bits the kind, bit 9 a variant), the frame +838 and three sprite records +840, +848, +856; the frame is counted up by 1 each call.
- V: while frame + 1 is below 21 it takes each part's scale from tbl_ResultLabelScaleCurves (copied to the stack, read two blocks at a time): kinds 0..15 one staggered curve per part (part 2 six frames and part 3 twelve frames after part 1), kinds 16, 32, 64 and 80 the part 2 curve for all parts, other kinds full size; with bit 9 set, the overshooting set.
- V: the position is pos x + 21 and pos y - 48, - 16 or - 8 by kind (even kinds 0..14: - 48, odd kinds 1..15: - 16, other kinds - 8); each part is drawn through sub_140261C54 with its scale triple when qword_143CD9DA8 is not set, then sub_1400D5800(g_CharaRenderer, 1).
- V: at frame 50 it first asks ResultLabel_ShowNext and sub_140268350 (either returning non-zero ends the call), then sets each part's byte +4 to 63 and bit 0 of +20 and starts a fade (ClutFade_SetTarget(4, 2, 7, unit slot, 0, -31, -31, -31, 0)); after frame 60 the same two calls run and +832 is cleared (the label ends).
- V (live, the census): read 273 times during one summon (2026-12-05).

## State touched

- Calls: [ResultLabel_ShowNext](ResultLabel_ShowNext.md), [ClutFade_SetTarget](ClutFade_SetTarget.md)

## Referenced by

- Observed behaviours: [ResultLabelsRunOnlyInsideTheDrawDepthRange](../behaviors/ResultLabelsRunOnlyInsideTheDrawDepthRange.md)
- Reads tables: [ResultLabelScaleCurves](../tables/ResultLabelScaleCurves.md)

## Notes

Name is ours (was sub_140268880). V (live 2026-12-04): in Enhanced qword_143CD9DA8 is set, so the parts are never drawn here; the labels on screen come from the HD interface, and tripling tbl_ResultLabelScaleCurves in place changed nothing on screen.

## Open questions

? what sub_140268350 checks.
