# SceneUnit_WayToTarget

- **Address:** `0x1401FD7E0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SceneUnit_WayToTarget(SceneUnit *unit)`
- **Callers:** SceneUnit_StartKnockSlide, sub_1401FDC70, sub_1401FD8EC, sub_1401FDD7C, sub_1401FD818, sub_1401FDA8C and the other step routines
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The way from a figure's tile (+0x88, +0x89) to its target tile (+0x8C, +0x8D): 0 -y, 1 +x, 2 +y, 3 -x; y is looked at first.

## Behavior

- V: y below the target's: 2; above: 0. Else x below the target's: 1; equal: 2; above: 3.

## Referenced by

- Called by: [SceneUnit_StartKnockSlide](SceneUnit_StartKnockSlide.md)

## Notes

Was sub_1401FD7E0.

## Open questions

None recorded.
