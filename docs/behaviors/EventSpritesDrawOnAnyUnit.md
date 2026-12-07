# EventSpritesDrawOnAnyUnit

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_RequestMotion](../functions/SceneUnit_RequestMotion.md), [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [SceneUnit_DrawFrame](../functions/SceneUnit_DrawFrame.md), [EventSprite_CopyToPage](../functions/EventSprite_CopyToPage.md), [ExtraSpritePage](../structs/ExtraSpritePage.md), [EvtchrBlock](../formats/EvtchrBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An event character sprite is not tied to the character it shows. Once a block is on an extra page, any unit asked for sequence 500 + k (page 0) or 600 + k (page 1) draws that block's frames, in battle too and with the HD picture; without opcode 0x7F it keeps its own palette, so the pose is the event character's shape in the unit's colours.

## Behavior

- V (code read): SceneUnit_StepSequence takes sequences 500..563 and 600..663 from the extra pages' sequence tables for every unit, and SceneUnit_DrawFrame builds frames 0xD2 and up from page 4 or 5 with the unit's own palette word (+22). Nothing checks which unit the block belongs to.
- V (seen live 2026-12-06, a random battle, Enhanced HD): block 11 copied into page 1 (EventSprite_CopyToPage, the HD slot set as EventSprite_LoadTask does, the owner set to 254 as opcode 0x59 does) and request 312 given to a generic Archer: the Archer was drawn as frame 24 of block 11 (a lying pose of the block's character) in HD, in the Archer's palette.
- V (seen live): during a battle turn with no event running, g_EventSpriteShowSide = 1 was not served (the page owner stayed 255).
- I: the per-frame requests of opcodes 0x58..0x5D are served only while an event scene runs (they live in the event scene's per-frame function).
- V (seen live): EventSprite_ApplyPalette(slot, 1, 0) then turned the same pose into the block character's own colours.
- V (code read): only two pages exist and an acting unit's attack frames need a free one (struct ExtraSpritePage), so at most two blocks show at once and a battle that keeps both pages loses attack poses.
- V (seen live 2026-12-07, a random battle, 9 of 9 ability uses): a block on page 0 (owner 254) when a unit's ability sequence (256..499) starts: SceneUnit_LoadExtraPage put the unit's second sheet on page 1 (owner 0x80 | n) and the unit drew frames 0xD2.. from page 0 in HD; blocks 79 (on a generic Knight), 9 (on Ramza) and 9 again after another unit's plain attack in between, with no wrong frames on any unit; with page 0 given back (owner 255, in-use and state 0, its HD slots as before) the next attack drew normally.

## Notes

The stock game uses this in battle: 33 story battle events load blocks (behaviour EventSpritesInStockScripts) and the battle effect script callers of SceneUnit_RequestMotion reach it from an ability's effect.

## Open questions

? how a block's own frames 35..39 look on a unit bound with opcode 0x5C (not tried).
