# BattleSequenceFile

- **Kind:** file format
- **Extension:** `seq`
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A classic battle sequence file (battle_<kind>_seq.bin): two header words, 256 sequence offsets into one copied block of frame and command bytes.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="first_second_page_sequence"></a>0x0 | first_second_page_sequence | `u16` | V | First sequence whose frames need the second sprite page. 120 in type1, type3, mon and the small files; 255 in battle_other_seq.bin. |
| <a id="sequence_limit"></a>0x2 | sequence_limit | `u16` | V | Sequences below this number may take the extra sprite page (SceneUnit_UpdateMotion); 194 in battle_mon_seq.bin, 255 in the other stock files. |
| <a id="sequence_offsets"></a>0x4 | sequence_offsets | `u32[256]` | V | Offsets of sequences 0 to 255 from the start of the command block; 0xFFFFFFFF means no sequence. Several sequences share a suffix by pointing into the same bytes. |
| <a id="data_size"></a>0x404 | data_size | `u16` | V | Length of the command block copied after this word. |
| <a id="command_block"></a>0x406 | command_block | `u8[]` | V | Sequence bytes: a byte below 0xFF starts a two-byte (frame, wait) entry; 0xFF introduces a command whose argument count is fixed by SceneUnit_StepSequence (0xDE applies the hit, 0xD4 plays a sound, 0xD5 restarts the sequence, 0xDD calls another sequence, 0xFD jumps, 0xFF ends it, and so on). |

## Behavior

- V (sequence parser at 0x14026E2C0): it stores the two header words, resolves each of the 256 offsets against the copied block (0xFFFFFFFF gives a null pointer) and advances the shared cursor by the block length.
- V: a battle unit runs sequence 2 x motion for the front view and 2 x motion + 1 for the back view (SceneUnit_UpdateMotion); motion 2 is special and takes a standing sequence from the 16-direction view table instead.

## Notes

The sequence file table at 0x140784610 (rows 0 to 7) names files 53 (type1), 55 (type3), 57 (cyoko), 58 (mon), 59 (other), 60 (ruka), 61 (arute) and 62 (kanzen). battle_type2_seq.bin and battle_type4_seq.bin exist in the pack but neither file table names them. The loader that reads rows 0 to 7 is at 0x14026F698.

## Open questions

? where battle_type2_seq.bin and battle_type4_seq.bin are read, if anywhere.
