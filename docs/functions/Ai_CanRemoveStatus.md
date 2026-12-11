# Ai_CanRemoveStatus

- **Address:** `0x14038D1EC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_CanRemoveStatus(int unit, int status)`
- **Callers:** sub_14038CEC4
- **Callees:** Action_BuildCurrentAction, Ai_PlanActionTargets, sub_14038C840

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells the AI whether the acting unit has a usable action that removes `status` from `unit` (resumable: it returns -1 while target planning is still running).

## Behavior

- V: for statuses 2 (KO), 8 (Stone) and 13 it returns 1 at once when bit 0x01 / 0x02 / 0x04 of the unit's AI profile +4 (byte_141872EDC) is clear.
- V: otherwise, over the acting unit's command row (up to 34 entries, index byte_14187235D), it builds each action (Action_BuildCurrentAction) and keeps those with flags4 bit 5 (removes statuses) whose status set holds `status`; not faith-based (bit 10) against a unit with innate Atheist (unit +0x5B & 0x40); not reflectable (bit 14) against innate Reflect (+0x5B & 0x02); not voiced (bit 8) while the acting unit is Silenced (its +0x62 & 0x08).
- V: each kept action counts in dword_143D1B50C; it is affordable when its MP cost (g_AiCurrentAction +18) is at most the acting unit's MP (+0x34; dword_143D1B514 = 1), else dword_143D1B510 = 1; then Ai_PlanActionTargets runs for it.
- V: result: 2 when byte_141871711 is set (after copying 16 words of AI state); else 1 when at least one action was kept and (none was unaffordable, or one was affordable, or g_AiHasMpRestorer is set); else 0.
- V (seen live 2026-12-06, a trace on the row read at 0x14038D2D4): during the turn of a unit on Auto-battle (Heal Allies) while an ally was KO'd, three calls, each walking the acting unit's whole command row (index in dl, the acting unit's AI number in rax).

## State touched

- Calls: [Action_BuildCurrentAction](Action_BuildCurrentAction.md), [Ai_PlanActionTargets](Ai_PlanActionTargets.md)
- Reads: [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md), [g_AiHasMpRestorer](../globals/g_AiHasMpRestorer.md)

## Referenced by

- Called by: [sub_14038CEC4](sub_14038CEC4.md)

## Notes

Name is ours.

## Open questions

? what byte_141871711 marks.
