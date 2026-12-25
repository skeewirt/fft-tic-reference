# SceneUnit_SwapPlaces

- **Address:** `0x1403038FC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_SwapPlaces(void *sceneA, void *sceneB)`
- **Callers:** sub_1401F128C
- **Callees:** sub_140268EE0, Unit_SetTile, BattleAnim_StartMotion

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Swaps two units' places: their scene positions, their tiles and layers, and restarts both units' motion.

## Behavior

- V: does nothing unless both scene objects and both their unit records (+0x148) are present.
- V: exchanges the scene objects' tile bytes +0x88..+0x8A and their words +0x78, +0x7A, +0x7C, +0x7E (I: the position and the facing).
- V: exchanges the units' +0x4F / +0x50 and the layer bit of +0x51; each unit keeps its own facing nibble.
- V: then for each unit: sub_140268EE0(scene), Unit_SetTile(slot, tile x, y, layer, facing word / 1024) and BattleAnim_StartMotion(scene word +0x1FC / 2, facing word, scene).

## State touched

- Calls: [Unit_SetTile](Unit_SetTile.md), [BattleAnim_StartMotion](BattleAnim_StartMotion.md)

## Referenced by

- Called by: [Deployment_DropHeldUnit](Deployment_DropHeldUnit.md)

## Notes

Read whole in IDA (2026-11-30); was sub_1403038FC. I: its caller sub_1401F128C (sound cue 0x12D, a UI message) is a deployment or formation screen step; not read whole.

## Open questions

? which player action reaches it (I: swapping two placed units at deployment).
