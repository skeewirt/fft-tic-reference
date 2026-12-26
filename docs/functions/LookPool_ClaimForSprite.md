# LookPool_ClaimForSprite

- **Address:** `0x140268FF4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `uint16_t LookPool_ClaimForSprite(int16_t sprite)`
- **Callers:** SceneUnit_BuildFromQueueEntry, sub_14026A048
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds or claims the look pool record for a sprite number and returns its index, or 0xFFFF when all 15 records are in use.

## Behavior

- V: walks the 15 records of 0x32D6 bytes at 0x140D005A0 and returns the index of the first one whose byte +1 equals the argument, after storing the low byte of the argument into its byte +0.
- V: when none matches it takes the first record whose byte +0 is zero, stores the low byte of the argument in +0 and +1 and returns its index.
- V: returns 0xFFFF when no record is free.
- V: first the record whose byte +1 equals the sprite (sets +0 to it), else the first record whose +0 is 0 (sets +0 and +1 to the sprite); 0xFFFF when all 15 are claimed.
- V (2026-12-26): SceneUnit_BuildFromQueueEntry gives the drawing object up when the answer is 0xFFFF: the unit is in the battle and is not drawn.

## Referenced by

- Called by: [SceneUnit_BuildFromQueueEntry](SceneUnit_BuildFromQueueEntry.md), [SceneUnit_RunRebuild](SceneUnit_RunRebuild.md)
- Observed behaviours: [LookPoolOfFifteenIsWiredIntoFixedSlots](../behaviors/LookPoolOfFifteenIsWiredIntoFixedSlots.md), [LookSlotsAlreadyInTheGame](../behaviors/LookSlotsAlreadyInTheGame.md), [OnlyTenDistinctLooksDrawCorrectly](../behaviors/OnlyTenDistinctLooksDrawCorrectly.md), [PoolRecordKeepsItsSpriteAcrossTheReset](../behaviors/PoolRecordKeepsItsSpriteAcrossTheReset.md)

## Notes

Structure: LookPoolRecord. Both stores and the comparison are single bytes. The name is ours (IDB: sub_140268FF4).

## Open questions

? the purpose of the second caller sub_14026A048.
