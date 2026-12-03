# JobTreePanel_Init

- **Address:** `0x1401334D0`
- **Area:** [Job tree](../areas/job-tree.md)
- **Prototype:** `JobTreePanel *JobTreePanel_Init(JobTreePanel *panel)`
- **Callers:** JobTree_Ctor
- **Callees:** sub_14028F46C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of one 456-byte panel record of the tree addon: clears the node pointers and empties the requirement and dependent entries.

## Behavior

- V: zeroes the four pointers at +0 .. +24 (panel node, Unit gadget, name board, title) and constructs the text formatter at +32 (sub_14028F46C).
- V: the 6 requirement entries from +136 and the 6 dependent entries from +280 (24 bytes each) get node 0, board 0, panel -1 (+16) and level -1 (+20).
- V: the 32 bytes from +424 (the cursor neighbour pairs) are zeroed, then its 16 words are set to 255.

## Referenced by

- Observed behaviours: [JobTreeLevelBoardsAndDependents](../behaviors/JobTreeLevelBoardsAndDependents.md)

## Notes

JobTree_RefreshAddon stores a dependent in the first dependent entry whose panel is negative, so these values are what make its entries append.

## Open questions

None recorded.
