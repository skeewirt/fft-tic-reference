# SceneUnit_MountAtMoveEnd

- **Address:** `0x1401FD2D0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_MountAtMoveEnd(uint8_t *unit)`
- **Callers:** sub_1401FE59C
- **Callees:** sub_1401FD0F8, SceneObject_FindByUnitIndex, SceneObject_FindBySlot, SceneUnit_SeatRider, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

At the end of a drawn unit's walk: a unit that ends on a mount gets on it, a mount that walked with a rider keeps it.

## Behavior

- V: first the tile the figure stands on is written into the battle record, for a rider or a mount into the partner's too (sub_1401FD0F8, Unit_SetTile).
- V: a unit whose byte +0x127 has bit 7 mounts the battle unit in its low 7 bits: the mount's tile, facing and flags are copied to the places kept for taking the move back, SceneUnit_SeatRider puts the unit on it, cue 40 plays unless bit 1 of +0x8F is set, and the achievement manager is told of a ride (on every one).
- V: otherwise the list of drawn units is searched for one on the same tile whose sprite (+0x0A) is 0x86, the chocobo's; the first whose slot is in neither of the dwords 0x140CF873C and 0x140C6AD8C is taken, and the unit sits on it; when that is the unit itself, nothing is done.
- V: when there is none and the unit itself is ridden (+0x12C bits 0 and 1 read 2), its partner is seated on it again.

## State touched

- Calls: [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_SeatRider](SceneUnit_SeatRider.md), [SoundCue_Play](SoundCue_Play.md)
- Reads: [g_SceneObjectList](../globals/g_SceneObjectList.md)

## Notes

Name is ours. Source: exe code read 2026-12-26. Read whole.

## Open questions

? what the two dwords stand for beyond 'a slot not to be sat on'.
