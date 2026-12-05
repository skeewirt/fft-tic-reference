# UIAddonRamzaJobChange_SetUnits

- **Address:** `0x14013C238`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddonRamzaJobChange_SetUnits(void *addon, void *unitInfoA, void *unitInfoB)`
- **Callers:** sub_14013F2C4 (passes agent +200 and +412, then sets agent +196 = 3)
- **Callees:** PreviewUnit_BuildSpriteRecord, CharaRender_RegisterSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the sprite records of the two figures and registers them on the 'JobBefore' and 'JobAfter' nodes.

## Behavior

- V: PreviewUnit_BuildSpriteRecord(addon +48, 182, unitInfoA +188, ...) and CharaRender_RegisterSlot on node +120 (JobBefore); PreviewUnit_BuildSpriteRecord(addon +80, 183, unitInfoB +188, ...) on node +128 (JobAfter).

## State touched

- Calls: [PreviewUnit_BuildSpriteRecord](PreviewUnit_BuildSpriteRecord.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md)

## Referenced by

- Appears in flows: [InBattleJobChangeScreen](../flows/InBattleJobChangeScreen.md)

## Open questions

None recorded.
