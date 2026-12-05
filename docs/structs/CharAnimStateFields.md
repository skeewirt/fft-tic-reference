# CharAnimStateFields

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The fields of the character animation state (the object CharaAnim_Step advances, one per drawn slot) that the CharAnimSeq reading touches; other fields exist and were not read here.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="shape"></a>`0x8` | shape | `uint16` | V | The shape; the animation table class is byte_140673301[4 x shape] (0..7, one CharAnimSeq table each). |
| <a id="frame"></a>`0x14` | frame | `int32` | V | The frame shown (set by opcode 1 to the operand). |
| <a id="offset_word"></a>`0x26` | offset_word | `int16` | I | Changed by opcodes 118 and 149..154; earlier notes call it the x offset (its reader was not followed). |
| <a id="animation_id"></a>`0x38` | animation_id | `int32` | V | The animation id: the first key of the CharAnimSeq row. |
| <a id="step"></a>`0x3C` | step | `int32` | V | The step: the second key of the CharAnimSeq row. |
| <a id="opcode"></a>`0x40` | opcode | `int32` | V | The step's opcode (CharAnimSeq opcode). |
| <a id="operand"></a>`0x44` | operand | `int32` | V | The step's operand (CharAnimSeq operand). |
| <a id="delay"></a>`0x48` | delay | `float` | V | The step's delay: the row's delay byte as a float; every step but opcode 1 sets the bits 0x800000 (about 1.2e-38, no wait). |

## Behavior

- V: CharaAnim_ReadStep fills +64 / +68 / +72 from the row (dword +8, bytes +12 and +13); CharaAnim_Step interprets them.

## Notes

Offsets are in decimal in the sheets (+8, +20, +38, +56, +60, +64, +68, +72).

## Open questions

? the reader of the offset word.
