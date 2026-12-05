# InBattleJobChangeScreen

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a pair of flagged battle units becomes the two-figure job change screen at the end of the preview-units event.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 flag"></a>1 flag | [OverrideEntry_FillUnitEntry](../functions/OverrideEntry_FillUnitEntry.md) | V | OverrideEntryData job_change_before / job_change_after set flag bits 8 / 9 of the unit entries. |
| <a id="2 find"></a>2 find | [EventPreview_RunJobChangeScreen](../functions/EventPreview_RunJobChangeScreen.md) | V | Called at the end of EventPreviewUnits_RunFrames; picks the first unit with bit 8 (figure A) and the first other with bit 9 (figure B). |
| <a id="3 build"></a>3 build | [UIAddonRamzaJobChange_Create](../functions/UIAddonRamzaJobChange_Create.md) | V | Creates the addon and loads UI addon row 31 (ffto_ramza_jobchange.uib); the two units fill the unit info records. |
| <a id="4 bind"></a>4 bind | [UIAddonRamzaJobChange_BindNodes](../functions/UIAddonRamzaJobChange_BindNodes.md) | V | Finds the nodes 'JobBefore' and 'JobAfter' and their 'Unit' parts. |
| <a id="5 sprites"></a>5 sprites | [UIAddonRamzaJobChange_SetUnits](../functions/UIAddonRamzaJobChange_SetUnits.md) | V | Builds the two sprite records and registers them on the parts. |
| <a id="6 run"></a>6 run | [EventPreview_RunJobChangeScreen](../functions/EventPreview_RunJobChangeScreen.md) | V | Shows guide 7021, waits for the screen, hides the addon, unregisters the slots and fades back. |

## Behavior

- V: the stock data sets the pair only in battle 311 (entries 4 and 3).

## Open questions

None recorded.
