# SceneUnit_StartKnockSlide

- **Address:** `0x1401FEABC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SceneUnit_StartKnockSlide(SceneUnit *user, SceneUnit *target)`
- **Callers:** sub_14026A7B8
- **Callees:** sub_140283AB8, SceneUnit_WayToTarget

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the slide of a unit that a hit knocks back: writes a path of one step into its scene object.

## Behavior

- V: the landing tile from the user's result bytes +0x1C4 (x), +0x1C5 (y), +0x1C6 (level) goes to the target's +0x8C..+0x8E.
- V: those bytes are in the summary of the action in the user's object (+0x1A8, its bytes +28..+30): the same tile for every target with the flag.
- V: +0xA4 (index of the next step) = 0, +0xA8 (count of steps) = 1, +0x125 = the unit's movement kind (sub_140283AB8).
- V: the step at +0xA9: bits 6-7 the way (0 +x, 1 -x, 2 -y, 3 +y) from the tile the figure stands on (+0x88, +0x89) to the landing tile, bit 5 the landing level, bits 0-1 kept as they were (tiles leapt over).
- V: +0x44 (speed factor, 0x1000 = walking) = 0x8000.

## State touched

- Calls: [SceneUnit_WayToTarget](SceneUnit_WayToTarget.md)

## Notes

Was sub_1401FEABC. The caller runs it when the result flags (+0x1D0) have bit 0x4000. The step list has room for 124 bytes, up to +0x125; the slide itself (SceneUnit_StepKnockSlide) walks any count.

## Open questions

None recorded.
