# UnitPanelBlocksAreRewritten

- **Kind:** observed behaviour
- **Scope:** engine (unit status panels)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_UnitStatusFillAlt](../functions/Battle_UnitStatusFillAlt.md), [sub_1402DF374](../functions/sub_1402DF374.md), [UnitPanel_FillEffectLine](../functions/UnitPanel_FillEffectLine.md), [sub_140242AFC](../functions/sub_140242AFC.md), [UnitPanelLayoutTable](../structs/UnitPanelLayoutTable.md), [SpriteRect](../structs/SpriteRect.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The rect blocks of the unit status panels live in the writable data section and the panel code rewrites parts of them at each fill, so some stock values are never drawn.

## Behavior

- V: frame block rect 6 (+0x48..+0x53) is overwritten at every fill with one of four 12-byte rects from per-language tables (0x1407B2768 language 0, 0x1407B2E30 language 3, 0x1407B2E60 language 2, 0x1407B2E90 other), indexed by the unit's state 0..3 computed into panel word +2; the same in sub_1402DF374, sub_1402F8684, sub_14032B1A4, sub_140338A28 and sub_1403980AC. So rect 6's stock values are never drawn.
- V: kind 1 rects 2 and 3: UnitPanel_FillEffectLine (0x140227CF8) rewrites rect 2's u, v, width and height from the effect label rect tables and rect 3's texture too, and recomputes the x of rects 2 and 3 from pristine copies of the kind 1 block (0x1407B2FB8 language 0, 0x1407B2FF8 language 3, 0x1407B2F00 other, 0x1407B2EC0 language 2) (0x140227DBC..).
- V: kind 2 rects 1 and 2: Battle_UnitStatusFillAlt rewrites their x as the pristine x plus the centring offset (pristine copies 0x1407B2F90 language 0, 0x1407B2F40 language 3, 0x1407B2798 other, 0x1407B2F68 language 2).
- V: other direct readers of the frame blocks (7 rects, rect 6 from the state table): sub_1402F8684, sub_14032B1A4, sub_140338A28, sub_1403980AC (0x1402F8954.., 0x14032B482.., 0x140338D18.., 0x140398389..).

## Open questions

None recorded.
