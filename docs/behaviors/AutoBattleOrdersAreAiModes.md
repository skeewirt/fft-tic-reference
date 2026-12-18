# AutoBattleOrdersAreAiModes

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_PlanByMode](../functions/Ai_PlanByMode.md), [sub_14038CA28](../functions/sub_14038CA28.md), [sub_14038CEC4](../functions/sub_14038CEC4.md), [sub_140320E18](../functions/sub_140320E18.md), [sub_14038D65C](../functions/sub_14038D65C.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A party unit on Auto-battle is planned by the same AI as the enemies; its order is a mode in its battle record (+492) that picks the plan step: Attack Enemy 12, Protect Ally 14, Heal Allies 16, Get to Safety 17.

## Behavior

- V: for a unit the player controls (record +5 & 8) the mode byte_141873062 is the record's +492; +493 is the unit the order names (the one to protect, or to attack).
- V (seen live 2026-12-17): Protect Ally wrote 14 and the unit picked, Get to Safety 17, Heal Allies 16; Protect Ally asks 'Select a unit to protect.' first (A on the unit, then A).
- V: mode 12 plans toward the named unit (sub_14038CA28), 14 also removes KO, Stone and Vampire where it can (sub_14038CEC4, Ai_CanRemoveStatus), 16 the approach (sub_140320E18) unless sub_14038D40C answers, then 14; 17 toward the unit sub_14038D8E8 mode 5 gives (sub_14038D65C).

## Open questions

? Attack Enemy's own value was not seen: 12 is read in the code; writing 12 and a unit into +492 / +493 was taken by the AI.
