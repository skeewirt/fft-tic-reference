# BattleUnitRecordEventFlags

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 512 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Two fields of the 512-byte battle unit record (g_PreviewUnitTable / g_BattleUnitTable) that the event and deployment code use.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="event_unit_id"></a>`0x191` | event_unit_id | `uint8` | V | The event unit id: the spawn entry's +32 when that is not 0xFF; matched by ScenePreview_FindEntry; the value of CharaControlId event_unit_id. |
| <a id="flag_word"></a>`0x1F8` | flag_word | `uint32` | V | Flag bits set from OverrideEntryData: bit 1 = dimmed and skipped on the deployment screen (deployment_dimmed), bit 8 = the 'before' figure of the job change screen (job_change_before), bit 9 = the 'after' figure (job_change_after); other bits are documented with their columns. |

## Behavior

- V: Deployment_Start collects the +401 of every unit with +504 bit 1; EventPreview_RunJobChangeScreen picks the units with bits 8 and 9.

## Notes

Offsets are decimal.

## Open questions

None recorded.
