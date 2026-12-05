# EffectCb_WorkCmd98Cmd80Eight

- **Address:** `0x14035DCA8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_WorkCmd98Cmd80Eight(short ctx, int slot)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback
- **Callees:** EventWork_RunCommand

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect callback: on its set-up state runs EventWork_RunCommand(152, 1, 1, 1), then EventWork_RunCommand(128, n, 3, 1) for n = 1..8 once and waits for the end state.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: state 1 runs EventWork_RunCommand(152, 1, 1, 1), then EventWork_RunCommand(128, n, 3, 1) for n = 1..8 and sets the state to 2; state 2 returns 2 (waits); state 3 sets it to 0 and returns 0.

## State touched

- Calls: [EventWork_RunCommand](EventWork_RunCommand.md)

## Notes

Name is ours (was sub_14035DCA8). Callback ids: 134.

## Open questions

? what the work-record command does here.
