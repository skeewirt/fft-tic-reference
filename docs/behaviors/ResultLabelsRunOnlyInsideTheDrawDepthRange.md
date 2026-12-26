# ResultLabelsRunOnlyInsideTheDrawDepthRange

- **Kind:** observed behaviour
- **Scope:** engine (battle results on the field)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneObjects_DrawAll](../functions/SceneObjects_DrawAll.md), [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md), [ResultLabel_AnimateScale](../functions/ResultLabel_AnimateScale.md), [BattleState_ShowGrowth](../functions/BattleState_ShowGrowth.md), [SceneSlotDrawBlock](../structs/SceneSlotDrawBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The labels over a unit hit by an action advance only while the unit has a draw depth of 1 to 383, and the battle does not go on before they have ended.

## Behavior

- V: SceneObjects_DrawAll steps a unit's label (+0x340 a label is up, +0x346 its frame) only when the draw depth (+0x138) is 1 to 383; with another depth it is left out for that frame.
- V: the depth comes from where the unit stands in the view, plus the amount of its drawing slot's depth box when it stands inside the box.
- V (seen live 2026-12-26): in battle state 40 (the banners for a unit that has grown) the battle waits for the labels of the action's targets. Two targets with a wrong depth never ended theirs, and the battle stood still.

## Open questions

None recorded.
