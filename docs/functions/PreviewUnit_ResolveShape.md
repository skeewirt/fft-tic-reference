# PreviewUnit_ResolveShape

- **Address:** `0x1400FCAB0`
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Prototype:** `void PreviewUnit_ResolveShape(unsigned idx, char *outShape, uint8_t *outPalette)`
- **Callers:** PreviewUnit_BuildSpriteRecord, sub_14022AA88, Unit_BuildPreviewSpriteRecord
- **Callees:** Unit_ResolvePreviewShape, SceneObject_FindByUnitIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves shape/palette for entry `idx` (<= 0x14) of the 21-entry preview table g_PreviewUnitTable (stride 512).

## Behavior

- V: calls Unit_ResolvePreviewShape with the record's look (+0) and job (+3); stores the shape at entry+399 and the palette at +400 and hands both to the caller. When the unit has an object in the scene (SceneObject_FindByUnitIndex) the caller gets that object's palette instead; the record keeps the resolved one.
- V: it writes the record each time a face is asked for: its callers are the battle's status figure, the roster's work record and sub_14022AA88, which every speech balloon, turn panel and timeline entry goes through. A shape an event script wrote into +399 therefore lasts only until that unit is shown in one of them; the figure on the field was queued from +399 when it was shown (ScenePreview_ShowEntry) and keeps its sheet.

## State touched

- Calls: [Unit_ResolvePreviewShape](Unit_ResolvePreviewShape.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)

## Referenced by

- Called by: [PreviewUnit_BuildSpriteRecord](PreviewUnit_BuildSpriteRecord.md), [Unit_BuildPreviewSpriteRecord](Unit_BuildPreviewSpriteRecord.md), [sub_14022AA88](sub_14022AA88.md)

## Notes

Bound check `idx <= 0x14` already admits index 20.

## Open questions

I: g_PreviewUnitTable is the battle unit table (same address 0x141853CE0, 21 x 0x200), zero outside battle; in battle the Status figure resolves through it (see PreviewUnit_BuildSpriteRecord).
