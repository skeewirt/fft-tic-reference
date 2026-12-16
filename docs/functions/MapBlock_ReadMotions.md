# MapBlock_ReadMotions

- **Address:** `0x14025080C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *MapBlock_ReadMotions(int *block)`
- **Callers:** MapBlock_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies one block of a map's motion data into the scene: the poses, the steps or what the layers hang on.

## Behavior

- V: kind 1: the count and that many poses of 80 bytes, to 0x140DDF050.
- V: kind 2: 8 x 8 x 16 steps of 4 bytes, motion by motion and in it layer by layer, to 0x140DE1A74 + 544 x (layer - 1) + 68 x motion.
- V: kind 3: 4 bytes a layer; the first is the layer it hangs on. Each layer is put at the pose its motion 0 begins with, and is moving when that first step names a next one.
- V: answers the address behind the block, or 0 for another kind.

## Open questions

None recorded.
