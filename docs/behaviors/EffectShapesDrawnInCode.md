# EffectShapesDrawnInCode

- **Kind:** observed behaviour
- **Scope:** engine (the effect callbacks EffectCb_TubeMesh8x8, EffectCb_SweptSurfaceMesh, EffectCb_SweptSurfaceMeshHalf, EffectCb_RoundMesh16x8 and EffectCb_ProfiledTubeMesh)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectCb_TubeMesh8x8](../functions/EffectCb_TubeMesh8x8.md), [EffectCb_SweptSurfaceMesh](../functions/EffectCb_SweptSurfaceMesh.md), [EffectCb_SweptSurfaceMeshHalf](../functions/EffectCb_SweptSurfaceMeshHalf.md), [EffectCb_RoundMesh16x8](../functions/EffectCb_RoundMesh16x8.md), [EffectCb_ProfiledTubeMesh](../functions/EffectCb_ProfiledTubeMesh.md), [EffectScript_RunEmitterTracks](../functions/EffectScript_RunEmitterTracks.md), [EffectScript_StartTimelinePhase](../functions/EffectScript_StartTimelinePhase.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Five effect callbacks draw a round shape around an upright axis from one emitter record: a tube (9 rings of 8 points), a swept surface (3 rings of 32), one row of it (2 rings of 32), a dome (9 rings of 16) and a ball (9 rings of 8). They read the same places of the record, with meanings of their own. Offsets below are the record's (format EffectEmitters).

## Behavior

- V: a pair (a, b) below is a + curve x (b - a) / 256, the curve read at the phase's frame. A curve holds 160 values and the frame is not wrapped, so a phase longer than 160 frames reads into the next curve.
- V: the place: the offset (+20..+30, curves_a bits 0..3) added to the anchor of the mode bits 9..11: 0x200 a map tile, 0x400 the caster, 0x600 the target, 0xA00 the map centre. 0x800 and 0xC00 add nothing. Read again at every frame, so the shape follows its anchor.
- V: the start radius: (+168, +172), curve in curves_b bits 16..19. The growth: a speed and a sum, both 0 at the start; after each step's drawing the speed grows by (+124, +136) and the sum by (+100, +112) plus the speed; the sum / 256 is added to the radius. Curves: curves_b bits 0..3 for the +100 pair, bits 4..7 for the +124 pair.
- V: the turn: (+92, +96), curve in curves_a bits 28..31, added to the angle at every step (4096 = one turn). Point i of a ring lies at radius x cosine on x and radius x sine on z.
- V (tube, swept surfaces): ring k (from 0), with n = k (k + 1) / 2: its radius is the shape's plus (k x (+108, +120) + n x (+132, +144)) / 256, its height (k x (+104, +116) + n x (+128, +140)) / 256, the first of each two on the curve of bits 0..3, the second on that of bits 4..7. Below 0 is up. The swept surfaces count the height four times.
- V (dome, ball): the height is a share of the radius: (+104, +116) / 256, changed by (+128, +140) at every ring; +108, +120, +132 and +144 are not read.
- V: the picture on every quad is the same rectangle: its corner (+44, +50) and (+46, +52) on the curve of curves_a bits 8..11, its size +32 and +34; +48 scrolls it down by that many 1/256 texels a step and wraps at its height. It is read as an 8-bit picture with the effect's palette 0, as the ribbons read theirs. The rectangle's upper edge lies on ring k + 1, its lower edge on ring k; from left to right it follows the angle.
- V: the blending: +36 bits 0..1 the mode (1 = added to the scene, seen live with the ribbons), bit 2 set = opaque.
- V: the brightness along the rings: row +60 of the shape's table. Rows 0 to 5 are its own: rising, falling, rising smoothly, falling smoothly, bright in the middle, full (the swept surface, with 3 values a ring row, rises and falls the same way in 0 / 2 and 1 / 3; the one-row surface has 0, 1 / 1, 0 / 0, 1 / 1, 0 / 0, 0 / 1, 1); a higher row reads past the table. It is multiplied by the three colour curves of the record when flags bit 0x40 is set, else by 128.
- V: the life: EffectScript_StartTimelinePhase sets the slot's state to 1 as the phase begins; the first call only sets the buffer up, and in the phase's last two frames the callback is called with state 3 (EffectScript_RunEmitterTracks) and frees it, drawing nothing. A step of a battle effect lasts two screen frames or more (EffectSequence_Run) and the callback is called on each: the turn and the scroll move on the step's first frame, the growth after its last. So the set-up step already shows the shape at its start values and lets it grow once, and the growth stays one step ahead of the turn (seen live 2026-12-30: 88 turns and 88 growths at the last drawing, where a start in the same step would give 87).
- V (seen live 2026-12-30, Enhanced view, the corner points read from the sprite records at every step): a tube with radius 20, ring step -1024 / 512, growth 128 and turn 32 stood 32 high with rings of 20 to 36, and after 90 steps the first ring was 65 wide and turned by 247 degrees; a swept surface with 40, -1024 / 2048 had rings of 40, 48 and 56, 16 apart in height; the one-row surface with step -512 was 8 high; a dome of radius 40 and height 256 was 40 high; a ball of radius 24 had rings of 0, 15, 20, 23, 23, 23, 20, 15 and 0 over 48. All five were played in an effect whose stock file starts no callback: nothing in the path asks which effect plays.
- V (data, 399 game files): 73 effects start one of the effect callbacks from their timeline; the tube is the one used most.

## Open questions

? the exact look of blend modes 0, 2 and 3 (I: half and half, subtract, add a quarter, as the original's blending modes).
