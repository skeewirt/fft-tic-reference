# AbilityHelp_SetCostSpeedElement

- **Address:** `0x1402A19BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void AbilityHelp_SetCostSpeedElement(AbilityHelp *help, int mp, int speed, uint8 element_mask, bool hide_all)`
- **Callers:** sub_1402A102C, sub_1402A1308
- **Callees:** GUINode_StopState, sub_1400FE9D0, sub_1401CD750, sub_14028F754, GUINode_FindState, GUINode_PlayState, Element_IconPart

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows or hides the MP cost, the speed and the element icon of the ability help panel.

## Behavior

- V: first walks the state list of the panel node (help[5], vector at node +616 / +624) and stops every state listed after 'Hide'.
- V: MP above 0 and not hide_all: the number is formatted into the text area at help +448 (arguments at +512) and 'ShowMp' plays; else 'HideMp'.
- V: speed above 0 and not hide_all: the same with the text area at +552 (arguments at +616) and 'ShowSpeed'; else 'HideSpeed'.
- V: the element: Element_IconPart(element_mask) unless hide_all; a non-zero part plays 'ShowElement' and is written to the image node help[54] (+248), else 'HideElement'.
- I: the second number is the ability's speed (charge time); the help panel shows it beside the MP cost.

## State touched

- Calls: [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [Element_IconPart](Element_IconPart.md)

## Referenced by

- Called by: [AbilityCard_ShowAbility](AbilityCard_ShowAbility.md), [AbilityCard_ShowCommand](AbilityCard_ShowCommand.md)

## Open questions

None recorded.
