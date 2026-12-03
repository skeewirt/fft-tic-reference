# JobTreeLevelBoardsAndDependents

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job tree](../areas/job-tree.md)
- **Affects:** [JobTree_RefreshAddon](../functions/JobTree_RefreshAddon.md), [JobTree_FillJobRecords](../functions/JobTree_FillJobRecords.md), [JobList_BuildForPartyUnit](../functions/JobList_BuildForPartyUnit.md), [JobList_Build](../functions/JobList_Build.md), [JobTreePanel_Init](../functions/JobTreePanel_Init.md), [JobTree_OnCursorEnter](../functions/JobTree_OnCursorEnter.md), [JobTree_OnCursorLeave](../functions/JobTree_OnCursorLeave.md), [JobTree_SetArrowState](../functions/JobTree_SetArrowState.md), [JobTree_SetLabelState](../functions/JobTree_SetLabelState.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

JobTree_RefreshAddon (the tree addon's build, vtable slot 4) writes every requirement's level once, on a board of the required job's panel, and records each panel's requirements and dependents (up to 6 each: arrow node, board, the other panel, the level); the hover and the fill set the arrows' and boards' states from those entries. A unit switch refills the records but not the boards. The job screen's fill rebuilds the job list on every pass and reads its entries as it loops.

## Behavior

- V (code read): JobTree_RefreshAddon looks the board TextBoardJobLv<side> up under the required panel's node, plays its LvNum state, writes the level and stores per required panel p, at tree + 72 + 456 p + 280 + 24 k (k = 0..5): the arrow node (+0), the board's component (+8; its node at +0x110) and the dependent's panel (+16, negative = none).
- V (seen live 2026-12-02): the boards keep the levels the build wrote for every later unit of the screen; hiding a board's node (visible flag +144) per unit hides that level, and the flag stays until written again.
- V (code read): JobTree_FillJobRecords calls JobList_BuildForPartyUnit(g_SelectedUnitIndex, g_RuntimeJobList, 3) at each fill (the unit switch's and the scroll's refills too), takes the loop's bound from the length then, and reads each entry as the loop reaches it.
- V (code read): JobList_BuildForPartyUnit hands JobList_Build a 4-byte block of the party unit: its job word (+36), byte +114 and the flag byte +112, which JobList_Build reads at +3 for the Bard / Dancer tests (0x40 / 0x80). The save record's own flag byte is +4.
- V (code read): the same pass stores each requirement on the panel that has it, 6 entries of 24 bytes from tree + 72 + 456 p + 136: the arrow node (+0), the board's component (+8), the required panel (+16) and the required level (+20); a dependent entry's +20 is a copy of that level. JobTreePanel_Init leaves all 12 entries of a panel {0, 0, -1, -1}, and a dependent goes into the first entry whose panel is negative.
- V (code read): JobTree_OnCursorEnter and JobTree_OnCursorLeave (the hovered panel's 12 entries) and the last loop of JobTree_FillJobRecords (every panel's 6 requirement entries, after the records are stored) hand the entries' arrow nodes and boards to JobTree_SetArrowState / JobTree_SetLabelState; an entry counts as met when the required panel's record has 0 at +132 and at least the entry's level at +68.
- V (seen live 2026-12-02, raised for a test): with the 12 entries of every panel put back to JobTreePanel_Init's values, JobTree_RefreshAddon run a second time on the same addon built them again; with other arrow nodes and boards named in the second run, those were found and got their levels, and the boards of the first run kept theirs. A run's entries copied back into the addon before a unit's fill made that fill and the hover light that run's arrows and boards.

## Open questions

? what the record fields +68 and +132 are named (read here as the job level and a locked flag).
