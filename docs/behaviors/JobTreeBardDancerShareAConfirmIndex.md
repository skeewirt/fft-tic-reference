# JobTreeBardDancerShareAConfirmIndex

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job tree](../areas/job-tree.md)
- **Affects:** [JobTree_HandleInput](../functions/JobTree_HandleInput.md), [JobTree_SetPanelRecord](../functions/JobTree_SetPanelRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Job Tree's confirm sends the focused panel as a list index: the panel itself below 18, panel - 1 from 18 on, so Bard's panel (17) and Dancer's (18) both send 17; and the tree's root state ('Bard' / 'Dancer') and its gender flag are set only when a record of job 91 or 92 is stored.

## Behavior

- V (code read): JobTree_HandleInput, on confirm (action 26) or the held flag, sends message 128 with the focused panel (tree +0x2FC8) when it is below 18, else that panel - 1: a list that held both Bard and Dancer would have two panels on one index.
- V (code read): JobTree_SetPanelRecord stores the record of list position pos in panel pos, +1 for jobs 92 and 93; only a record of job 91 or 92 stops one root state, plays the other and writes the gender flag (+0x2FD0 = 1 for 91), which JobTree_HandleInput's direction step reads to skip panel 18 (flag set) or 17. A fill with neither job leaves the state and the flag as the previous unit's fill set them.
- V (seen live 2026-12-02, raised for a test so that Knight is refused to 0x40 and the tree's records are stored by job index): on a woman's tree A on Mime's panel (19, sent as 18) opened Mime's requirements and the panel of the Bard spot opened two locked Lv. 5 requirements.

## Open questions

? whether a mouse click on a panel reaches message 128 by the same confirm path.
