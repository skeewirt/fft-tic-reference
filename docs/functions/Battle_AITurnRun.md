# Battle_AITurnRun

- **Address:** `0x14038A468`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 __fastcall Battle_AITurnRun()`
- **Callers:** `Battle_AITurnPrepare` (`0x14031F534`), `sub_140320C4C`, `sub_14038A410`, `Ai_WeighReachTiles`
- **Callees:** `Ai_RestoreTrialUnits`, `Ai_SaveTrialUnits`, `sub_140281434`, `Ai_TrialApplyAction`, `Ai_TrialMoveUnit`, `sub_140279370`, `BTurn_FinishUnit`, `Battle_TurnEngine`, `sub_14030A488`, `sub_14038BB68`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one AI trial: applies the candidate action on the preview unit table, lets the turn engine play on (up to 255
steps), scores the outcome and restores the engine state.

## Behavior

- V: saves `dword_14186B040`, `dword_14186B044` and `dword_1407B0708` before running and restores them on abort
  (`LABEL_53`).
- V: loops `Battle_TurnEngine(0)` up to 255 times (`word_141872594`).
- V: code `0x300` -> `sub_14030A488(slot)` (end-of-turn effects).
- V: code `0x200` -> `Ai_TrialApplyAction` validates the pending action; on success it clears `unit[0x61]` bits 1/3,
  `unit[0x1EF]` bits 1/3 and `unit[0x18D] = -1` (the charge resolves); on failure it restores the engine state and
  returns 0.
- V: code `0x100` -> `sub_14038BB68(0, slot)` scores the plan, sets the AI table byte `xmmword_1418724B8+slot = 1`,
  and clears `unit[0x1B8]` so the engine can finish the turn.
- V: the tail of the function scores the simulated outcome (it does not choose; the planner compares the scores): for
  each unit, HP x 128 / max HP, plus `tbl_AiStatusValue[s]` (0x1407B22F0) for each status s of 0..39 the unit has
  (Blindness and Silence scaled by a per-unit AI byte / 4; Confusion, Vampire and Charmed halved under some conditions;
  some statuses counted only under conditions), plus an MP term and 51 for each of 7 words of the unit (+0x1A..) that equals a word the AI stored at qword_141873070 (? their meaning); units of the
  acting side add, the others subtract; the total is kept in the high word of `dword_1418716D0`.
- V: the plan's move (`Ai_TrialMoveUnit`) is played before the action, or after it when byte_1418716B4 is not 0. An action whose
  `Ai_TrialApplyAction` answers 0 drops the whole trial (the units are restored, the answer is 0).
- V: in a trial Battle_Rand15 answers a constant, so an outcome is the middle one; a hit is taken as landing whatever its chance,
  and the chance is kept beside the plan (`Ai_ComparePlans`).
- V: it uses `sub_140279370` (facing/pose) when the chosen action needs one.
- V (seen live 2026-12-24, the addition at 0x14038A9D3 traced per unit): the MP term counts for a KO'd unit too, so knocking out
  a unit that still has MP is worth less than -192 (two goblins of one battle: 192 and 180); a unit's own share is what is added
  for the acting side and subtracted for the other.
- V: run with no action (byte_1418716BD = 0) by Ai_WeighReachTiles, the score is what standing on the tile alone is
  worth: the same number on every tile unless something about the tile changes a unit (seen live: 229 on 10 of 10 tiles).
- V (2026-12-26): the sum over the units is kept in a signed 16-bit word (0x1418716D2), without a limit test.
- V (2026-12-26): after each answer of the turn engine it looks through the units: the trial goes on while any unit there is Readying or
  Performing (+0x61 & 9), whoever it is, and ends when none is. So a trial made while another unit charges runs till that charge has come
  off too, 255 answers at most.
- V (2026-12-26): its way back into a trial left half done asks the byte 0x141872596, which no instruction writes: every trial starts anew
  and runs to its end.
- V (seen live 2026-12-28): the division HP x 128 / max HP (0x14038A844) is made for every unit the AI has a number for, without a test:
  a unit whose greatest HP is 0 closes the game (integer divide by zero).

## State touched

- Calls: [Ai_RestoreTrialUnits](Ai_RestoreTrialUnits.md), [Ai_SaveTrialUnits](Ai_SaveTrialUnits.md), [Ai_TrialApplyAction](Ai_TrialApplyAction.md), [Ai_TrialMoveUnit](Ai_TrialMoveUnit.md), [BTurn_FinishUnit](BTurn_FinishUnit.md), [Battle_TurnEngine](Battle_TurnEngine.md)

## Referenced by

- Called by: [Ai_ReconsiderChargedAction](Ai_ReconsiderChargedAction.md), [Ai_WeighReachTiles](Ai_WeighReachTiles.md), [Battle_AITurnPrepare](Battle_AITurnPrepare.md)
- Observed behaviours: [AiJudgesEachStatusItWouldGive](../behaviors/AiJudgesEachStatusItWouldGive.md), [AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable](../behaviors/AiJudgesStatusesThroughTheFortyBitSetsAndAValueTable.md), [AiPlanningRunsToItsEnd](../behaviors/AiPlanningRunsToItsEnd.md), [AiSumsOverAllUnitsAreNarrow](../behaviors/AiSumsOverAllUnitsAreNarrow.md), [TheAiHandlesSixteenUnitsOnTheField](../behaviors/TheAiHandlesSixteenUnitsOnTheField.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

Same engine as the player path; the difference is that the AI never shows the command menu and can run several engine
steps in one frame. `sub_14031F534` prepares the per-unit AI table before this runs.

## Open questions

The full scoring formula (it is a large table-driven block) and how the Auto command routes player units here.
