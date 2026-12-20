# sub_1400EAFD0

- **Address:** `0x1400EAFD0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char sub_1400EAFD0(void *page, int index, int kind, unsigned int value)`
- **Callers:** sub_1402C53F0 (the victory page task)
- **Callees:** sub_140142014

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one award entry of a won battle on the victory page's spoils panel.

## Behavior

- V: when the page's panel (the UI root's page +144, its panel +80 with a node at +48) exists and index is 3 or less, it calls sub_140142014(panel, index + 1, kind, value); entries 4 and up draw nothing.
- V: panel line 0 is drawn by the victory task itself (sub_140142014(panel, 0, 1, dword_14376CF10): the level gil, spoils +48), so the award entries take lines 1..4.
- V: the victory task sub_1402C53F0 calls it for every award entry in groups of four, padding with kind -1 (a hidden line); with no entry it hides lines 1..4.

## State touched

- Calls: [sub_140142014](sub_140142014.md)

## Referenced by

- Called by: [sub_1402C53F0](sub_1402C53F0.md)
- Observed behaviours: [VictoryPageSpoilsPanel](../behaviors/VictoryPageSpoilsPanel.md)

## Open questions

None recorded.
