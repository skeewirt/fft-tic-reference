# BattleLabel_ShowNumber

- **Address:** `0x14014B4B8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char BattleLabel_ShowNumber(__int64 screen, unsigned int slot, int heal, int mp, int unused, int n1, int n2, int n3, char keep)`
- **Callers:** ResultLabel_ShowNext
- **Callees:** GUINode_FindDescendant, GUINode_FindPartByName, GUITextNode_SetTextFormat, GUINode_FindState, GUINode_PlayState, sub_14014B47C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the number label over a unit (damage or recovery of HP or MP) and plays the label state that styles it: HPDamage, MPDamage, HPHeal or MPHeal.

## Behavior

- V: does nothing for a slot above 20 or when the slot has no number node (screen +144 * slot + 64).
- V: finds the four digit groups Num04, Num03, Num02, Num01 and their 'Num' text parts; writes each of n1, n2, n3 that is not negative with '%d', in that order from Num04; groups left over are hidden (node byte +416 = 0).
- V: the state played is one of four names, index 2 x heal + mp: HPDamage, MPDamage, HPHeal, MPHeal; then the Show state. Nothing else selects the style: no argument says how the damage was dealt.
- V: when keep is 0 it calls sub_14014B47C(screen, slot) first.
- V: ResultLabel_ShowNext calls it with heal = the label kind (task +834) & 1; its second call passes heal 0, mp 1 and keep 1.

## State touched

- Calls: [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUITextNode_SetTextFormat](GUITextNode_SetTextFormat.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Called by: [ResultLabel_ShowNext](ResultLabel_ShowNext.md)

## Notes

Name is ours. The look of each state (colour, motion) is in the label widget, not in the code.

## Open questions

? what sub_14014B47C clears; ? the colours the four states give.
