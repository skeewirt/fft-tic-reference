# JobTreeLevelBoardsAndDependents

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job tree](../areas/job-tree.md)
- **Affects:** [JobTree_RefreshAddon](../functions/JobTree_RefreshAddon.md), [JobTree_FillJobRecords](../functions/JobTree_FillJobRecords.md), [JobList_BuildForPartyUnit](../functions/JobList_BuildForPartyUnit.md), [JobList_Build](../functions/JobList_Build.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

JobTree_RefreshAddon (the tree addon's build, vtable slot 4) writes every requirement's level once, on a board of the required job's panel, and records each panel's dependents (up to 6: arrow node, board, dependent panel); a unit switch refills the records but not the boards. The job screen's fill rebuilds the job list on every pass and reads its entries as it loops.

## Behavior

- V (code read): JobTree_RefreshAddon looks the board TextBoardJobLv<side> up under the required panel's node, plays its LvNum state, writes the level and stores per required panel p, at tree + 72 + 456 p + 280 + 24 k (k = 0..5): the arrow node (+0), the board's component (+8; its node at +0x110) and the dependent's panel (+16, negative = none).
- V (seen live 2026-12-02): the boards keep the levels the build wrote for every later unit of the screen; hiding a board's node (visible flag +144) per unit hides that level, and the flag stays until written again.
- V (code read): JobTree_FillJobRecords calls JobList_BuildForPartyUnit(g_SelectedUnitIndex, g_RuntimeJobList, 3) at each fill (the unit switch's and the scroll's refills too), takes the loop's bound from the length then, and reads each entry as the loop reaches it.
- V (code read): JobList_BuildForPartyUnit hands JobList_Build a 4-byte block of the party unit: its job word (+36), byte +114 and the flag byte +112, which JobList_Build reads at +3 for the Bard / Dancer tests (0x40 / 0x80). The save record's own flag byte is +4.

## Open questions

? what the dependent entry's +20 field holds (copied from the arrow's record at +228).
