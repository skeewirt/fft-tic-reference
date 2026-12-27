# MapFace_BucketFromDepth

- **Address:** `0x1400CB55C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapFace_BucketFromDepth(float *depth)`
- **Callers:** MapMesh_DrawTexturedQuads, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a map face's depth into its draw-order bucket, from 12 to 380.

## Behavior

- V: the depth is the mean of floats +8 and +12 when dword_142E80090 is set, else float +4 x 0.25; the bucket is that, cut to an integer, shifted right by 2.
- V: a bucket of 380 or more becomes 380 (the dword at 0x14066DDC4 holds 380), one below 12 becomes 12; the bucket is written to the dword at +0 and returned.
- V: the frame's ordering table has 384 buckets (DrawFrame_Flip), so faces past bucket 380 all share it.

## Referenced by

- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md), [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md), [WhatIsDrawnInFrontInABattle](../behaviors/WhatIsDrawnInFrontInABattle.md)

## Open questions

None recorded.
