# EffectRequest

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 236 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The request an effect is started with: who acts, which units or tile it is aimed at, and which units only stand by. The running effect's copy is at 0x141873080.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="target_count"></a>`0x0` | target_count | `uint16` | V | Number of units aimed at; 0 with a tile as the target. | [SceneUnit_BuildStrikeRecord](../functions/SceneUnit_BuildStrikeRecord.md) |
| <a id="bystander_count"></a>`0x2` | bystander_count | `uint8` | V | Number of units not aimed at. |  |
| <a id="element"></a>`0x3` | element | `uint8` | V | The action's element, 0 for none. |  |
| <a id="targets"></a>`0x4` | targets | `uint8[192]` | V | 16 entries of 12 bytes: word +0 (0 a unit, else a tile), word +4 the drawing slot or the tile's x, byte +5 of a unit the kind of result, word +6 the level, word +8 the tile's y. | [SceneUnit_BuildStrikeRecord](../functions/SceneUnit_BuildStrikeRecord.md) |
| <a id="caster_kind"></a>`0xC4` | caster_kind | `uint16` | V | 0: the caster is a unit. |  |
| <a id="caster_slot"></a>`0xC8` | caster_slot | `uint8` | V | The caster's drawing slot. |  |
| <a id="bystanders"></a>`0xD0` | bystanders | `uint8[16]` | V | Drawing slots of the units not aimed at. |  |
| <a id="tile_x"></a>`0xE0` | tile_x | `uint16` | V | The tile aimed at: x. |  |
| <a id="tile_layer"></a>`0xE2` | tile_layer | `uint16` | V | The tile's level. |  |
| <a id="tile_y"></a>`0xE4` | tile_y | `uint16` | V | The tile's y. |  |
| <a id="item"></a>`0xE8` | item | `uint16` | V | The item used. |  |

## Behavior

- V: units are named by drawing slot here, not by battle slot.
- V: the bystanders come from the drawing slots 0 to 15.

## Referenced by

- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Open questions

? whether an effect's particle memory would hold more than 16 targets at a time.
