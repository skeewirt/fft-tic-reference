# StatusPropertyRecordHasNoIconField

- **Kind:** observed behaviour
- **Scope:** engine (status property table)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [StatusProperties](../tables/StatusProperties.md), [BattleStatusIconFlagMasks](../tables/BattleStatusIconFlagMasks.md), [SceneUnit_CycleStatusIcon](../functions/SceneUnit_CycleStatusIcon.md), [sub_140279110](../functions/sub_140279110.md), [sub_140278CF0](../functions/sub_140278CF0.md), [sub_140274DB0](../functions/sub_140274DB0.md), [Status_FilterPendingSets](../functions/Status_FilterPendingSets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 16-byte status property record has no icon: its first two bytes are read by nothing and the status icon shown over a unit comes from the flag-mask table and a scene-unit routine.

## Behavior

- V: the record's readers are: byte +2 (priority) Status_ComparePriority at 0x14027912F and Status_PickHighestPriority; byte +3 (countdown) Unit_SetStatusCountdown at 0x140278D50; bytes +4 and +5 (group flags) Status_BuildFlagMasks at 0x140274E06 and 0x140274E48; bytes +6 to +10 (cancels) and +11 to +15 (blocked by) Status_FilterPendingSets at 0x1403054AE and 0x140305457 and Battle_StatusApply through folded operands.
- V: bytes +0 and +1 are read by no function and are 0 in all 40 stock rows.
- V: the overhead status icon is picked from the 40 dword flag masks at 0x1406735D0; SceneUnit_CycleStatusIcon draws an index 0 to 21 over the unit's scene flag words, so there is no per-status icon in the executable's status record.

## Open questions

? the names of the ten flag groups the group-flag bytes feed.
