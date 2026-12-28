# SceneUnit_PlaceUnseatedRider

- **Address:** `0x140268F68`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 SceneUnit_PlaceUnseatedRider(__int64 unit)`
- **Callers:** BattleAct_EndStep, Battle_TurnStep, SceneUnit_ApplyStatusVisuals, sub_14020435C
- **Callees:** SceneUnit_ReleasePartner, Unit_SetTile, sub_140268EE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a rider that left its mount on its own tile and breaks the pair.

## Behavior

- V: nothing unless the dword at scene unit +0x19C is not 0.
- V: SceneUnit_ReleasePartner; the bytes +0x1A0, +0x1A4, +0x1A2 go to +0x88, +0x89, +0x8A; sub_140268EE0; Unit_SetTile(the unit's record, x, y, layer, facing = dword +0x7C / 1024); +0x19C is cleared.

## State touched

- Calls: [SceneUnit_ReleasePartner](SceneUnit_ReleasePartner.md), [Unit_SetTile](Unit_SetTile.md)

## Notes

Was sub_140268F68.

## Open questions

None recorded.
