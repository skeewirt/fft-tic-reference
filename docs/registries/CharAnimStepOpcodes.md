# CharAnimStepOpcodes

- **Kind:** registry
- **Area:** [Graphics](../areas/graphics.md)
- **Resolved by:** [CharaAnim_Step](../functions/CharaAnim_Step.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The CharAnimSeq opcodes CharaAnim_Step acts on; every other value is a no-op step.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="skipstep"></a>-1 | `SkipStep` |  | V | Skips to the next step at once. |
| <a id="showframe"></a>1 | `ShowFrame` |  | V | Shows the frame named by the operand and keeps the row's delay (the only opcode that does). |
| <a id="addoffset"></a>118 | `AddOffset` |  | V | Adds the signed operand to the offset word (+38). |
| <a id="restart"></a>144 | `Restart` |  | V | Restarts the animation at step 0. |
| <a id="offsetplus1"></a>149 | `OffsetPlus1` |  | V | Adds +1 to the offset word. |
| <a id="offsetplus2"></a>150 | `OffsetPlus2` |  | V | Adds +2. |
| <a id="offsetminus1"></a>153 | `OffsetMinus1` |  | V | Adds -1. |
| <a id="offsetminus2"></a>154 | `OffsetMinus2` |  | V | Adds -2. |

## Behavior

- V: every step but opcode 1 replaces the delay with the float bits 0x800000 (no wait); the values 0, 148, 152 and 102 seen in rows do nothing.

## Notes

The operand and delay are the bytes at +12 and +13 of the row.

## Open questions

? what the rows with the no-op opcodes were meant to do.
