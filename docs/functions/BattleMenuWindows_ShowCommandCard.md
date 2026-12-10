# BattleMenuWindows_ShowCommandCard

- **Address:** `0x14010182C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMenuWindows_ShowCommandCard(void *agent, void *card)`
- **Callers:** sub_14022CBE4, EventMenu_NodeListTask
- **Callees:** sub_1402A286C, sub_1402A1308

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows a filled command card in the battle menu windows: the help panel is shown when the card has a job part, and the card is drawn.

## Behavior

- V: with the agent's window object (+72) present, the help panel (+3376) is shown or hidden by sub_1402A286C(panel, job part present, 2), the job part being present when the card's dword +1472 is above 0.
- V: when it is above 0 the card is drawn by sub_1402A1308(window + 4096, card).
- I: its twin sub_140101888 does the same for an ability card (dword +64, mode 3, sub_1402A102C).

## Notes

Name is ours (was sub_14010182C).

## Open questions

? what the card's dword +1472 holds (the job part is filled from +1488).
