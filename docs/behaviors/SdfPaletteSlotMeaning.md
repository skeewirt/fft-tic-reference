# SdfPaletteSlotMeaning

- **Kind:** observed behaviour
- **Scope:** engine (UIFontSet, SDFFont shader)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [GUIFontTable_Load](../functions/GUIFontTable_Load.md), [SDFFontRenderer_Flush](../functions/SDFFontRenderer_Flush.md), [GUITextNode_Draw](../functions/GUITextNode_Draw.md), [UIFontSetRuntimeRow](../structs/UIFontSetRuntimeRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What each slot of the 192-byte SDF text palette entry does in the text shaders, read from the shader file's compiled pixel and vertex programs; the UIFontSet columns feed them (see UIFontSetRuntimeRow).

## Behavior

- V: fill pass (pixel program 0x3558): reads the entry's offsets 64, 96, 128, 144, 160 and 176. Glow: s = saturate(d x [72]); glow = s x s x (3 - 2 s) x [160].a x node alpha x (1 - coverage); rgb += glow x [160].rgb; alpha += glow x [188].
- V: [188] is uploaded as 1 minus the font set's glow additive value, so a glow additive of 1 makes the glow purely additive and 0 makes it an ordinary premultiplied layer; the five-tap path repeats the glow term.
- V: shadow pass: the vertex program (0x640) moves the quad by ([80], [84]) x the glyph scale; the pixel program (0x1450) gives rgb = [112..114] and alpha = [115] x node alpha x smoothstep(saturate((d - [88]) / [92])).
- V: the flush replaces the outline colour [144] by the fill colour [128] when the entry's outline width (+68 of the CPU entry) is 0, and writes [104] = outline width x 64 (0 for the 84 of 100 font sets with no outline width).

## Open questions

None recorded.
