# RenderPresentationTablesNeverHoldTheirKey

- **Kind:** observed behaviour
- **Scope:** engine (nxd table access)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [NxdEntry_GetRow](../functions/NxdEntry_GetRow.md), [MessageWindowAnimation_DurationFrames](../functions/MessageWindowAnimation_DurationFrames.md), [SeadEvent_Switch](../functions/SeadEvent_Switch.md), [PostEffectLut_Load](../functions/PostEffectLut_Load.md), [MapMesh_InitNodeFlags](../functions/MapMesh_InitNodeFlags.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

None of the rendering, message window, subtitle, credit and UI path tables listed here repeats its own index key at row +0: that dword is 0 (or an empty string) on every row and no reader loads it.

## Behavior

- V: for Brightness, MessageWindowAnimationType, NovelIcon, the PostEffect family, RefinedBgAnim, the RefinedBgMesh and RefinedBgUI tables, SeadEvent, SeadStateParameter, UIButton, UICreditLineArt, UIFilePathExchange, UIOpCredit, UISituationSubtitlesShowtime, UISubtitlesComponent and UISubtitlesTimeline, every row has 0 at +0 and every reader skips it, so the rule 'a column at offset 0 that holds the row's own key is the key' does not apply.
- M: UIOpCredit +0 is 1 on exactly the four rows whose text is empty and 0 on the other 51; OpeningCredit_Start reads the row dwords +4, +8, +0xC, +0x10 and +0x18 only, so the correlation is a data property.
- M: RefinedBgMeshNode +0x0C is non-zero on many rows (-1, -100, -2 .. -8) and RefinedBgMeshPolygon +0x0C (layer) is 0 on all 4037 rows; no reader touches the first.

## Notes

Companion of FirstDwordOfTableRowsIsNeverRead, which covers the shared row access code.

## Open questions

None recorded.
