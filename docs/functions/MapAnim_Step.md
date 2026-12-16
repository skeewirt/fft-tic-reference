# MapAnim_Step

- **Address:** `0x1400C7664`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapAnim_Step(void *anim, float step)`
- **Callers:** CharaRenderer_Update
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances every running picture animation of the battle map by one frame.

## Behavior

- V: for each of the 32 entries whose run state is 2, each of its nine tracks with a count adds the step to its position.
- V: at the end of the track, kinds 2, 4 and 7 stay on the last value and the entry's state becomes 1; every other kind starts again from what is left over, at most 4.
- V (seen live 2026-12-15): the position grows by 60 a second while nothing is paused.

## Referenced by

- Called by: [CharaRenderer_Update](CharaRenderer_Update.md)
- Reads file formats: [MapAnimFile](../formats/MapAnimFile.md)

## Notes

CharaRenderer_Update passes 0 while the battle is paused.

## Open questions

None recorded.
