# JobTreeRootStateMovesPanels

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Job tree](../areas/job-tree.md)
- **Affects:** [JobTree_SetPanelRecord](../functions/JobTree_SetPanelRecord.md), [UIAnim_ApplyTrack](../functions/UIAnim_ApplyTrack.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A position key (tag 5002, duration 0) in a JobTree root state ('Bard' / 'Dancer') moves a panel node: its sprite, pedestal, glove target, pad step and confirm all follow, and the other state's key puts it back; the arrows (LayerBranches nodes) do not follow.

## Behavior

- V (seen live 2026-11-30, raised for a test: a key on Mime +200 px added to 'Dancer' and Mime's own origin to 'Bard', value block copied from ffto_jobchange_ver03's 'Num08' keys): on a woman's tree Mime's panel drew at the new spot, the glove landed there, the pad stepped onto it and A opened Mime's requirements; a man's tree in the same session showed it back in place; the arrows into Mime stayed.
- V (seen live 2026-12-02, raised for a test: keys for eight panels in each of the two states, panels of the top row among them): every panel drew on its state's spot for a unit of each sex, in either order of units and for the first unit shown; the level boards of a moved panel (its own child nodes) moved with it, the glove and the confirm followed.

## Open questions

? whether a key with duration above 0 animates the move on a unit switch.
