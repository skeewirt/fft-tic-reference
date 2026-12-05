# UIAddonRamzaJobChange_Create

- **Address:** `0x1401CA03C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *UIAddonRamzaJobChange_Create(void *agent)`
- **Callers:** EventPreview_RunJobChangeScreen
- **Callees:** Mem_Alloc, sub_1401D1970, UIAgent_AttachAddon

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Allocates and builds the in-battle job change addon and attaches it to the UI agent.

## Behavior

- V: allocates 136 bytes (Mem_Alloc), runs the addon base constructor (sub_1401D1970) and sets the vtable ffto::Game::UI::UIAddonFFTORamzaJobChange (0x140710E28).
- V: clears the two sprite slots (+48 and +80 = -1, bytes +76 / +77 and +108 / +109 = -1) and attaches the addon to the agent (UIAgent_AttachAddon).

## State touched

- Calls: [Mem_Alloc](Mem_Alloc.md), [UIAgent_AttachAddon](UIAgent_AttachAddon.md)

## Referenced by

- Appears in flows: [InBattleJobChangeScreen](../flows/InBattleJobChangeScreen.md)

## Notes

Layout: record UIAddonFFTORamzaJobChange.

## Open questions

None recorded.
