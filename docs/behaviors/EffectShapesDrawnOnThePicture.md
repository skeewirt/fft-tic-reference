# EffectShapesDrawnOnThePicture

- **Kind:** observed behaviour
- **Scope:** engine (the effect callbacks EffectCb_ScrollGrid6x4, EffectCb_ScrollGrid16x8, EffectCb_ScrollGrid2x2, EffectCb_WavyScrollGrid16x8, EffectCb_SpiralOverlay and EffectCb_SpiralAtUnit)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectCb_ScrollGrid6x4](../functions/EffectCb_ScrollGrid6x4.md), [EffectCb_ScrollGrid16x8](../functions/EffectCb_ScrollGrid16x8.md), [EffectCb_ScrollGrid2x2](../functions/EffectCb_ScrollGrid2x2.md), [EffectCb_WavyScrollGrid16x8](../functions/EffectCb_WavyScrollGrid16x8.md), [EffectCb_SpiralOverlay](../functions/EffectCb_SpiralOverlay.md), [EffectCb_SpiralAtUnit](../functions/EffectCb_SpiralAtUnit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Six effect callbacks draw a flat shape on the picture itself from one emitter record: three grids that cover the screen, a grid with running waves, and a spiral in the middle or around a unit. Offsets below are the record's (format EffectEmitters); the code reads them 20 bytes further from its base.

## Behavior

- V: the picture is 374 x 240 units and begins at x 69, y 0 of the stored corners (the draw offset is -69, 0 in a battle; read live 2026-12-31): x on the picture = stored x - 69, its middle is stored (256, 120).
- V (seen live 2026-12-31, Enhanced, 16:9): the 374 x 240 units are stretched over the whole window, with nothing empty at the sides: a cell of 64 x 64 was 219 x 192 pixels in a view of 1280 x 720 (1280 / 374 and 720 / 240). Circles become ellipses, 1.14 times wider.
- V: only EffectCb_SpiralAtUnit asks for a place in the scene; the others do not follow the camera.
- V: a pair (a, b) is a + curve x (b - a) / 256 (curve 0 = a). curves_a, curves_b and colour_curves are the dwords +8, +12 and +16.
- V: the blending: +76 bits 0..1 the mode, bit 2 set = opaque, as +36 of the round shapes. The picture is read as they read theirs: 8 bits a pixel, the effect's palette 0.
- V: every quad shows the same rectangle, half of +168 wide and half of +170 high. Its corner starts at (+20, +22) for the grids, (+184, +186) for the spirals, and scrolls inside a field of that same size, so the picture must hold +168 x +170 texels that repeat after half.
- V (grids): the scroll is (+92, +96) / 256 texels a step (curves_a bits 28..31) in the direction (+46, +52) (4096 = one turn; curves_a bits 8..11). (Spirals): (+124, +136) / 256 across and (+128, +140) / 256 down (curves_b bits 4..7).
- V: the brightness: row +78 of the shape's table, 4096 = full, times the three colour curves with flags bit 0x40, else 128. The grids have one value for each row corner from top to bottom and nothing across: 5 values for 6 x 4, 9 for 16 x 8 and the waves, 3 for 2 x 2; the spirals 6, one a ring from the inside out. Rows: 0 rising, 1 falling, 2 rising smoothly, 3 falling smoothly (2 x 2: as 0 and 1), 4 bright in the middle, 5 dark in the middle, 6 full.
- V (grids): the cells begin at (69, 0): 6 x 4 of 64 x 64, 16 x 8 of 32 x 32, 2 x 2 of 187 x 128. All are 256 high, so the lowest 16 units lie below the picture; the first two are 384 and 512 wide, so they run past its right edge.
- V (waves): corner (c, r), c 0..16 and r 0..8, lies at x = 48 c - 3 + X, y = 48 r - 64 + Y. Y = amplitude x sin(p + c x 131072 / length + r x skew) x cos(q + r x 131072 / fade): amplitude (+104, +116), length (+100, +112), fade (+102, +114; 0 = none), skew (+108, +120). X is the same with c and r exchanged: amplitude (+128, +140), length (+124, +136), fade (+126, +138), skew (+132, +144). All on curves_b bits 0..3; angles 4096 a turn; a length of 32 is one cell, so the wave is 1.5 x the value long in units.
- V (waves): each step p grows by (+32, +38) and q by (+34, +40) for Y (curves_a bits 4..7), by (+56, +62) and (+58, +64) for X (curves_a bits 12..15), from 0.
- V (spirals): ring k, 0 to 5, with n = k (k - 1) / 2. Radius = (+32, +38) + (k x (+92, +96) + n x (+100, +112)) / 256. Angle of its first point = 16 x (+68, +72) + k x (+156, +162) + n x (+180, +182), 4096 a turn; its 16 points are 256 apart. The curves: curves_a bits 4..7, 28..31, curves_b bits 0..3; curves_a bits 16..19, curves_b bits 12..15, 24..27.
- V (spirals): the centre of ring k = (+20, +26), (+22, +28) (curves_a bits 0..3) plus (k x v + n x w) / 256, v the length (+46, +52) in the direction 16 x (+44, +50) (curves_a bits 8..11), w the length (+58, +64) in the direction 16 x (+56, +62) (curves_a bits 12..15). For EffectCb_SpiralOverlay x and y count from the picture's left upper corner (187, 120 = the middle), for EffectCb_SpiralAtUnit from the unit's place.
- V: the depth, +84: in a battle of Enhanced the free view is always on (dword_142E7FC98 is set at start-up, unk_142E7FAFC is 1), and then the number itself is not used. The grids and EffectCb_SpiralAtUnit are linked at 1, in front of everything. EffectCb_WavyScrollGrid16x8 and EffectCb_SpiralOverlay are linked at 382, behind the map and the units, when +84 is 256 or more, else at 1.
- V (seen live 2026-12-31): waves with +84 = 383 filled the sky behind the map; a grid of 16 x 8 with 383 lay in front of everything.
- V (spirals): nothing adds up over time but the scroll: the shape changes only as its curves do.
- V (spirals): quad i of band k lies between rings k and k + 1 and points i and i + 1; the rectangle's upper edge on ring k, left to right with the angle.
- V (seen live 2026-12-31, the corners read from the sprite records at several steps): all corners of the 16 x 8 and the 2 x 2 grid as above; the waves (length 128, amplitude 20 and 10) and both spirals (radius 16, step 4096, growth 512, twist 200, growth 40: rings of 16, 32, 50, 70, 92 and 116) within one unit.

## Open questions

None recorded.
