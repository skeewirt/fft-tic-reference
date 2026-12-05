# EventFade_ApplyToUnitGroup

- **Address:** `0x140241EC4`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void EventFade_ApplyToUnitGroup(const uint8_t *rec)`
- **Callers:** EventScript_Run, sub_1401EBA34, sub_1401F014C, sub_1401FA530, sub_140210AF0
- **Callees:** SceneGroup_ResolveId, SceneUnit_TestGroupMember, ClutFade_UnitSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a colour fade to every drawn unit of a scene group (or to one unit).

## Behavior

- V: the record is {word id +0, mode +2, r +3, g +4, b +5, duration +6}: SceneGroup_ResolveId(id); for each unit that matches (SceneUnit_TestGroupMember) it calls ClutFade_UnitSlot(mode, duration, slot, r, g, b); it stops after the first when the id names a single unit.
- V: callers seen: sub_140210AF0 (battle state 83, deployment: change -31 on each channel, mode 0) and sub_1401F014C (state 84: mode 4, change 0), for the units listed in dword_1437A02D0.

## State touched

- Calls: [SceneGroup_ResolveId](SceneGroup_ResolveId.md), [SceneUnit_TestGroupMember](SceneUnit_TestGroupMember.md), [ClutFade_UnitSlot](ClutFade_UnitSlot.md)

## Referenced by

- Observed behaviours: [DeploymentDimmedUnitsAreSkippedByTheCursor](../behaviors/DeploymentDimmedUnitsAreSkippedByTheCursor.md)

## Open questions

None recorded.
