# sub_1401ACAA4

- **Address:** `0x1401ACAA4`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void sub_1401ACAA4(void *screen, int state, int oldState)`
- **Callers:** (through the guild screen's object)
- **Callees:** UIGuide_Set, UIGuide_Show, sub_1401E30EC, sub_1400EBDCC, sub_1400EBE0C, sub_1400EC488, sub_1400EC554, sub_1401D1EAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets a new state of the Warriors' Guild screen: hands it to each of its pages and sets the footer guide text and the input mode for it.

## Behavior

- V: calls each page object of the screen's list (a1[10]..a1[11]) through its +200 entry with (state, oldState) after storing the state at the page's +64.
- V: the guide text per state (UIGuide_Set): 6001 for 20, 6021 for 21, 22 and 44, 6010 for 23, 46 and 48, 6020 for 26; for 43 (the Recruit list) 6022 when candidate 0's +1 (0x1408E6CB1) is not 0xFF, else 5027.
- V: for state 43 it calls sub_1401E30EC(qword_143CD9E38, 0, 3) when candidate 0's +1 is not 0xFF, else with 3 (also 1 for state 24, 2 otherwise in the listed states).
- I: 5027 / mode 3 is the 'no candidates' state (a full party); the texts themselves were not read.

## State touched

- Calls: [UIGuide_Set](UIGuide_Set.md), [UIGuide_Show](UIGuide_Show.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Open questions

? its real name and the screen object's layout.
