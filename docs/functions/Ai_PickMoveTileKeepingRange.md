# Ai_PickMoveTileKeepingRange

- **Address:** `0x140321344`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_PickMoveTileKeepingRange(int distance)`
- **Callers:** sub_140320F2C, sub_14038CCF8
- **Callees:** sub_140321394

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Raises the distance the AI keeps from its target to at least 3 when it has a line or arc action.

## Behavior

- V: when the acting unit's target (profile +5) is on the other side and the unit has a line or arc action (profile +6 bit 0, set for flags4 bit 22 / 23), the distance argument passed to sub_140321394 is raised to at least 3.
- I: purpose: keep the unit at a distance from which its line / arc action can reach.

## State touched

- Reads: [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md)

## Notes

Name is ours.

## Open questions

None recorded.
