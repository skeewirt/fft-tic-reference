# EffectScriptOpcodes

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [EffectScript_Run](../functions/EffectScript_Run.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The opcodes of the effect scripts run by EffectScript_Run (handler table tbl_EffectScriptHandlers, 0x1406830F0, 120 slots, opcode = instruction word & 0x1FF). 0x00..0x2B and 0x2C / 0x2D have handlers (0x2C, 0x2D and 0x05 do nothing); 0x2E..0x77 are an empty function. The script context has four child slots (+16), four counters (+24), a frame counter (+44) and the target index (+42).

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="jumpyield"></a>0 | `JumpYield` |  | V | 4 bytes: jump to word +2 and yield. |
| <a id="jump"></a>1 | `Jump` |  | V | 4 bytes: jump to word +2. |
| <a id="spawnchild"></a>2 | `SpawnChild` |  | V | 4 bytes: start a child script at word +2 into child slot byte1 >> 4. |
| <a id="killchild"></a>3 | `KillChild` |  | V | 2 bytes: end the child in slot (byte1 >> 4) & 3. |
| <a id="end"></a>4 | `End` |  | V | 2 bytes in the stock scripts: ends the script (the handler returns 2; a shared CRT stub). |
| <a id="nop"></a>5 | `Nop` |  | V | 2 bytes: nothing. |
| <a id="setcallback"></a>6 | `SetCallback` |  | V | 4 bytes: attach effect callback word +2 to callback slot (byte1 >> 2) & 0x3F (EffectScript_OpSetCallback). |
| <a id="callcallback"></a>7 | `CallCallback` |  | V | 4 bytes: call effect callback word +2 at once (EffectScript_OpCallCallback). |
| <a id="setcamerapos"></a>8 | `SetCameraPos` |  | V | 8 bytes: camera position = words +2, +4, +6 << 12. |
| <a id="savecamerapos"></a>9 | `SaveCameraPos` |  | V | 2 bytes. |
| <a id="restorecamerapos"></a>10 | `RestoreCameraPos` |  | V | 2 bytes. |
| <a id="setcameraangles"></a>11 | `SetCameraAngles` |  | V | 8 bytes: camera angles = words +2, +4, +6. |
| <a id="savecameraangles"></a>12 | `SaveCameraAngles` |  | V | 2 bytes. |
| <a id="restorecameraangles"></a>13 | `RestoreCameraAngles` |  | V | 2 bytes. |
| <a id="setcameraveca"></a>14 | `SetCameraVecA` |  | V | 8 bytes: a third camera vector (renderer +147548) = words +2, +4, +6. |
| <a id="savecameraveca"></a>15 | `SaveCameraVecA` |  | V | 2 bytes. |
| <a id="setcounter"></a>16 | `SetCounter` |  | V | 4 bytes: counter byte1 >> 6 = word +2. |
| <a id="jumpifcountereq"></a>17 | `JumpIfCounterEq` |  | V | 6 bytes: jump to word +4 when the counter == word +2. |
| <a id="jumpifcounterge"></a>18 | `JumpIfCounterGe` |  | V | 6 bytes: jump when counter >= word +2. |
| <a id="jumpifcountergt"></a>19 | `JumpIfCounterGt` |  | V | 6 bytes: jump when counter > word +2. |
| <a id="jumpifcounterle"></a>20 | `JumpIfCounterLe` |  | V | 6 bytes: jump when counter <= word +2. |
| <a id="jumpifcounterlt"></a>21 | `JumpIfCounterLt` |  | V | 6 bytes: jump when counter < word +2. |
| <a id="jumpifword32eq"></a>22 | `JumpIfWord32Eq` |  | V | 6 bytes: jump to word +4 when context word +32 == word +2. |
| <a id="jumpifword32gt"></a>23 | `JumpIfWord32Gt` |  | V | 6 bytes: jump when context word +32 > word +2. |
| <a id="jumpifword32lt"></a>24 | `JumpIfWord32Lt` |  | V | 6 bytes: jump when context word +32 < word +2. |
| <a id="jumpifchildcount"></a>25 | `JumpIfChildCount` |  | V | 6 bytes: jump to word +4 when the used child slots == word +2. |
| <a id="jumpifchild"></a>26 | `JumpIfChild` |  | V | 4 bytes: jump to word +2 when child slot byte1 >> 4 is used. |
| <a id="jumpifnochild"></a>27 | `JumpIfNoChild` |  | V | 4 bytes: jump when that slot is empty. |
| <a id="jumpifcounterne"></a>28 | `JumpIfCounterNe` |  | V | 6 bytes: jump when counter != word +2. |
| <a id="jumpateffectend"></a>29 | `JumpAtEffectEnd` |  | V | 4 bytes: jump to word +2 once the frame counter reaches the effect's length. |
| <a id="jumpaftertargets"></a>30 | `JumpAfterTargets` |  | V | 4 bytes: jump once the frame counter passes the per-target timeline's end. |
| <a id="jumpiftargetcount"></a>31 | `JumpIfTargetCount` |  | V | 4 bytes: jump to word +2 when the target count == byte1 >> 2. |
| <a id="inccounter"></a>32 | `IncCounter` |  | V | 2 bytes. |
| <a id="deccounter"></a>33 | `DecCounter` |  | V | 2 bytes. |
| <a id="addcounter"></a>34 | `AddCounter` |  | V | 4 bytes: counter += word +2. |
| <a id="subcounter"></a>35 | `SubCounter` |  | V | 4 bytes: counter -= word +2. |
| <a id="restorecameraveca"></a>36 | `RestoreCameraVecA` |  | V | 2 bytes. |
| <a id="updateparticles"></a>37 | `UpdateParticles` |  | V | 2 bytes: moves, draws and retires the particles (EffectScript_OpUpdateParticles). |
| <a id="spawnemitter"></a>38 | `SpawnEmitter` |  | V | 2 bytes: spawn emitter (word >> 10) & 0xF. |
| <a id="loadphysics"></a>39 | `LoadPhysics` |  | V | 2 bytes: loads gravity and drag (EffectScript_OpLoadPhysics). |
| <a id="runtimeline"></a>40 | `RunTimeline` |  | V | 2 bytes: one frame of the effect's timeline (EffectScript_OpRunTimeline). |
| <a id="runtargettimeline"></a>41 | `RunTargetTimeline` |  | V | 4 bytes: one frame of the per-target timeline, a child script at word +2 per target. |
| <a id="reset"></a>42 | `Reset` |  | V | 2 bytes: clears the emitter track state and the frame counter. |
| <a id="resettargettimeline"></a>43 | `ResetTargetTimeline` |  | V | 2 bytes: clears the per-target timeline state. |
| <a id="nop2c"></a>44 | `Nop2C` |  | V | 2 bytes: nothing. |
| <a id="nop2d"></a>45 | `Nop2D` |  | V | 2 bytes: nothing. |

## Behavior

- V: the instruction word's low 9 bits are the opcode; byte 1's top bits pick the operand register: >> 6 a counter, >> 4 a child slot, >> 2 a callback slot or a target count; opcode 0x26 takes bits 10..13.
- V: the jumps take an absolute offset into the script (the context's +6 is set to it).
- V: slots 0x2E..0x77 hold the shared empty function, which returns nothing useful: a script must not use them.
- V: the script is section 2 of the effect file (header dword 2); child scripts (0x02, 0x29) start inside the same section (EffectScriptCtx_Alloc gets the parent's base and the offset), so every jump and child offset counts from the section's start. Of the 46 handlers 0x00..0x2D (each one's returns read), only 0x00 (JumpYield) returns 0 (yield) and 0x04 returns 2 (end); every other returns 1 and the run goes on with the next instruction.
- V (data, the 399 effect files the English pack's file table names, both columns: 397 + 2 alternates, 2026-12-04): every instruction reached from offset 0 and from every jump or child target decodes with the lengths above, with no overlap; the stock scripts use 13 opcodes only (0x00, 0x04, 0x05, 0x06, 0x16, 0x1D, 0x1E, 0x1F, 0x25, 0x27, 0x28, 0x29, 0x2A); opcode 0x05 often carries upper bits (byte 1 = 0x10..0x40) that its handler ignores (the Potion's script starts with it); 476 bytes in all lie where no instruction reaches (most files end with one such word).

## Notes

Names are ours. The camera vectors: position (renderer +147596, ints at +147700), angles (+147564, words at +147676), a third vector (+147548).

## Open questions

? what the context word +32 holds (0x16..0x18); ? what the third camera vector is.
