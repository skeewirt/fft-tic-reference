# JobTree_SetPanelRecord

- **Address:** `0x14013420C`
- **Area:** [Job tree](../areas/job-tree.md)
- **Prototype:** `void JobTree_SetPanelRecord(JobTreeAddon *a1, JobRecord *rec, int pos)`
- **Callers:** JobTree_FillJobRecords
- **Callees:** CharaRender_RegisterSlot, SpriteRecord_SetPaletteBits, sub_140409774, sub_140409ECC, JobTreePanel_FillTexts

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores a job record into the tree panel slot and sets the panel's Lock/Unlock/LvNum UI states.

## Behavior

- V (seen live 2026-11-30, raised for a test so that a woman's job list lacked Knight (76): and held every other job): her Job Tree showed Archer on Knight's spot, every later job one spot early and one panel drawn with pieces of another sprite: panels, their sprites and render slots follow the list position, never the job id.
- V: slot = pos; if rec->jobId - 92 <= 1 (Dancer or Mime) slot++, because one of Bard and Dancer is missing from the list. So Mime (93) at list position 18 lands on panel 19.
- V: if slot > cap (stock 0x13) return. Copies the 148-byte record to addon+9192+148*slot; stores slot+80 at addon+9284+148*slot and registers a render slot via CharaRender_RegisterSlot.
- V: fills the name board's texts through sub_14029B140 (JobTreePanel_FillTexts; name via JobTreePanel_SetJobIcon with locked = (rec.state == 2)), then plays LvNum for an unlocked record (state 0) and LvNone for any locked one (state 1 or 2), and Unlock / LockReleased / LockUnreleased by state (rec+132); ShowUse/HideUse by rec+141.
- V: the Bard/Dancer branch (record job id 91 or 92) is how the tree shows one sex's view: it stops one and plays the other of the states 'Bard' / 'Dancer' on the tree root node (addon +0x2F78, component JobTree) and keeps the choice at addon +0x2FD0 (1 = job 91). In the stock uib those root states hold six state-link tracks (tag 5028) aimed by name at Bard, Dancer, LineGeomancerDancer, LineDragoonDancer, LineOratorBard and LineSummonerBard (the 'Dancer' state also an opacity track on LineGeomancerDancer): one file, both panels on their own spots, the other sex's panel and its arrows hidden (seen live 2026-11-13: male shows Bard, female shows Dancer).

## State touched

- Calls: [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md), [SpriteRecord_SetPaletteBits](SpriteRecord_SetPaletteBits.md), [JobTreePanel_FillTexts](JobTreePanel_FillTexts.md)
- Reads: [JobRecord.jobId](../structs/JobRecord.md#jobid), [JobRecord.state](../structs/JobRecord.md#state), [JobRecord.showUse](../structs/JobRecord.md#showuse), [g_CharaRenderMgr](../globals/g_CharaRenderMgr.md), [g_UINameTable](../globals/g_UINameTable.md)
- Writes: [JobRecord.jobId](../structs/JobRecord.md#jobid), [JobRecord.state](../structs/JobRecord.md#state), [JobRecord.showUse](../structs/JobRecord.md#showuse)

## Referenced by

- Called by: [JobTree_FillJobRecords](JobTree_FillJobRecords.md)
- Observed behaviours: [BardDancerRefusedBySex](../behaviors/BardDancerRefusedBySex.md), [JobTreeBardDancerShareAConfirmIndex](../behaviors/JobTreeBardDancerShareAConfirmIndex.md), [JobTreeLockState](../behaviors/JobTreeLockState.md), [JobTreePanelCountLimits](../behaviors/JobTreePanelCountLimits.md), [JobTreePanelLookups](../behaviors/JobTreePanelLookups.md), [JobTreeRootStateMovesPanels](../behaviors/JobTreeRootStateMovesPanels.md), [UnitFigureRenderSlotNumbers](../behaviors/UnitFigureRenderSlotNumbers.md)

## Notes

Panels are indexed by LIST POSITION (+1 shift), not by job key.

## Open questions

None recorded.
