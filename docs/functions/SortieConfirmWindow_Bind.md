# SortieConfirmWindow_Bind

- **Address:** `0x140144CF8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SortieConfirmWindow_Bind(UIAddonFFTOBattleSortieConfirm *a1)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the sortie confirm window's nodes.

## Behavior

- V: finds 'SortieConfirm' (addon +0x30) and 'Button01' to 'Button03' (addon +0x38 onward) and adds three radio items for the buttons.

## Open questions

? the caller (the addon's setup virtual was not traced).
