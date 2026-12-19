# HeldItemSequenceFile

- **Kind:** file format
- **Area:** [Graphics](../areas/graphics.md)
- **Read by:** [HeldItemSequences_Parse](../functions/HeldItemSequences_Parse.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

fftpack/unit/battle_wep1_seq.bin and battle_wep2_seq.bin: the sequences the held-item sprite layer plays (a body sequence starts one with 0xFF 0xF2 01 n). EquipSprite_BuildPieces interprets them.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown_0"></a>+0 | unknown_0 | `u32` | ? | 0 in both stock files. |
| <a id="sequence_offsets"></a>+4 | sequence_offsets | `u32[256]` | V | Offset of sequence n from +1030 (corrected 2026-12-19: HeldItemSequences_Parse adds it to where the data is copied); 0xFFFFFFFF = none (94 sequences in each stock file). |
| <a id="sequence_data_length"></a>+1028 | sequence_data_length | `u16` | V | Length of the sequence data (HeldItemSequences_Parse copies that many bytes). |
| <a id="sequence_data"></a>+1030 | sequence_data | `u8[]` | V | Per entry: a frame byte and a wait byte, or 0xFF and a command. Argument bytes per command (EquipSprite_BuildPieces): 0xD3 1, 0xD4 0, 0xD5 0 (restart), 0xD6 1, 0xD7 1, 0xD8 1 (frame offset), 0xD9 2, 0xDA 0, 0xDB 1 (base wait), 0xDC 0 (return), 0xDD 1 (call sequence), 0xDE 0, 0xDF 0, 0xE0 0, 0xE1 0, 0xE2..0xE4 1, 0xE5..0xE8 2, 0xE9 1, 0xEA 2, 0xEB 0, 0xEC 0, 0xED..0xF0 1, 0xF1 2, 0xF2 2 (start layer a with sequence b), 0xF3..0xF5 1, 0xF6 1 (sound cue n - 1), 0xF7 3, 0xF8 2, 0xF9 2, 0xFA 3, 0xFB 2, 0xFC 2 (loop), 0xFD 1 (jump), 0xFE / 0xFF end. A frame byte is added to the type's first frame and the 0xD8 offset. |

## Behavior

- V (data, 2026-12-12): read with these lengths, every sequence of both stock files ends on 0xFF 0xFE with no unknown command.
- V (code read 2026-12-19): the look loader parses the two held-item files into the sequence tables of g_HeldItemSpriteTables (0x140D383D0 + 6208 x n, the second half of each block; HeldItemSequences_Parse), and fftpack/unit/battle_eff1_seq.bin, in the same format, into the one of g_EffectSpriteTables. The stock effect file holds sequences 0..25.

## Notes

Our name.

## Open questions

? why the ordinary sword swing did not show the frame the file's sequence 0 opens with (I: the swing plays another sequence than 0).
