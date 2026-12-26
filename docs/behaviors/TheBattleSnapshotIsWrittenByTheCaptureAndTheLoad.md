# TheBattleSnapshotIsWrittenByTheCaptureAndTheLoad

- **Kind:** observed behaviour
- **Scope:** engine (battle captures)
- **Area:** [Save data](../areas/save-data.md)
- **Affects:** [Battle_SaveCapture](../functions/Battle_SaveCapture.md), [sub_1402181EC](../functions/sub_1402181EC.md), [Battle_RestoreCapture](../functions/Battle_RestoreCapture.md), [SceneUnit_RunRebuild](../functions/SceneUnit_RunRebuild.md), [SceneUnit_BuildFromQueueEntry](../functions/SceneUnit_BuildFromQueueEntry.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 668,112 bytes at 0x1408167A0 are filled whole in two ways only: from the running battle, and from a payload. Two lists inside them belong to the running battle at the same time.

## Behavior

- V: Battle_SaveCapture fills them from the running battle, sub_1402181EC from a payload of the save manager (made from an earlier capture, or read from a save).
- V: g_UnitLookPoolIndex (+0xC5B8) and g_UnitSceneSlotIndex (+0xC60C) lie inside the region and are the live lists: SceneUnit_BuildFromQueueEntry and SceneUnit_RunRebuild write them while the battle runs, and a battle's start sets the second to -1. A payload copied in therefore replaces them at once, before the restore itself.
- V: a payload is made by copying the region (0x140217F62) and packing the picture memory behind it.

## Open questions

None recorded.
