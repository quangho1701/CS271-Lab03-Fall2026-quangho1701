# Lab 03: The Pipeline Detective

**Student name:** Quang Ho

## Instructions

1. Run `make sim` from the repository root.
2. Open the generated `dump.vcd` in Surfer.
3. Use Writeback and Execute signals to investigate the five mystery instructions.
4. Record what you observed. Explain any interpretation with evidence from the waveform.

## Clue collection

Use `WB_write_en` to locate each meaningful register write. At each event, record the cycle, destination register, and value. Register addresses may appear in hexadecimal or decimal. For example, `0xa` is register `X10`.

| Instruction # | Cycle reaching WB | Destination register (`WB_rd_addr`) | Value written (`WB_ex_out`) |
|---|---:|---|---:|
| 1 | 5 | X9 (`0x09`) | 7 (`0x7`) |
| 2 | 9 | X10 (`0x0a`) | 12 (`0xc`) |
| 3 | 13 | X11 (`0x0b`) | 19 (`0x13`) |
| 4 | 17 | X12 (`0x0c`) | 15 (`0xf`) |
| 5 | 21 | X13 (`0x0d`) | 15 (`0xf`) |

If a value does not match your expectations, record what appeared and check the signal format, scope, and cursor position before changing your answer.

## Datapath deduction

### Instruction 3

Inspect the Execute-stage activity for Instruction 3 and compare it with the corresponding Writeback result.

**What values entered the ALU? Identify the signals you used.**

> At cycle 11, `EX_exec_n = 7` and `EX_exec_m = 12`. The ALU operand signals confirm `alu_op_a = 7` and `alu_op_b = 12`; `EX_exec_a` is unused for this instruction. `alu_out = 19`.

**What operation best explains those inputs and the result? Show the calculation or logical relationship.**

> Addition: `7 + 12 = 19`. Earlier Writeback events put 7 in X9 and 12 in X10. `EX_alu_cmd = 4` selects addition, and at cycle 13 Writeback sends 19 to X11. This supports `ADD X11, X9, X10`.

### Instruction 4

**What Execute-stage evidence supports your interpretation of Instruction 4?**

> At cycle 15, `EX_exec_n = 19` (the value previously written to X11), `EX_exec_m = 4`, and `alu_out = 15`. `EX_alu_cmd = 5` with `EX_invert_b = 1` implements `19 + ~4 + 1 = 15` in 64-bit arithmetic. At cycle 17, `WB_rd_addr = 12` and `WB_ex_out = 15`. This supports `SUB X12, X11, #4`.

### Instruction 5

**What Execute-stage evidence supports your interpretation of Instruction 5?**

> At cycle 19, `EX_exec_n = 15` (X12), `EX_exec_m = 7` (X9), `EX_alu_cmd = 1` (ORR), and `alu_out = 15`: `0x0f OR 0x07 = 0x0f`. At cycle 21, Writeback sends 15 to X13. This supports `ORR X13, X12, X9`.

## Reading the waveform yourself

These questions require you to inspect your own waveform.

**1. What cycle does Instruction 1 reach Writeback? What cycle does Instruction 2 reach Writeback?**

> Instruction 1: cycle 5 (`WB_write_en` becomes 1, with X9 and value 7 on the Writeback signals).
>
> Instruction 2: cycle 9 (`WB_write_en` becomes 1, with X10 and value 12 on the Writeback signals).

**2. How many cycles apart are consecutive Writeback events? What in the program accounts for that spacing?**

> Consecutive meaningful Writeback events are 4 cycles apart (5, 9, 13, 17, 21). Each mystery instruction is followed by three `NOP`s in `mystery.mem`; the pipeline therefore receives the next meaningful instruction four instruction slots later. The register-file values change at the following rising edges (cycles 6, 10, 14, 18, and 22).

## Reconstructed instruction sequence

Write your best-supported assembly interpretation. Include the destination register and the source register or immediate for each instruction.

```assembly
MOVZ X9,  #7
MOVZ X10, #12
ADD  X11, X9,  X10
SUB  X12, X11, #4
ORR  X13, X12, X9
```

## Evidence and confidence

Which signals gave you the strongest evidence? Where are you least certain, and what additional signal or observation would help you decide?

> `WB_write_en`, `WB_rd_addr`, and `WB_ex_out` identify the five destinations and results. The matching `EX_exec_n`, `EX_exec_m`, `alu_out`, `EX_alu_cmd`, and `EX_invert_b` values at Execute cycles 11, 15, and 19 establish the arithmetic and logical operations. For instructions 1 and 2, Execute cycles 3 and 7 show a zero ALU operand combined with immediate values 7 and 12, and later Writeback confirms both values; the `mystery.mem` instruction encodings identify their precise mnemonic as `MOVZ` (often displayed as the `MOV` alias). X9 through X13 in `register_file` change to 7, 12, 19, 15, and 15 at the subsequent clock edges. The waveform alone is least specific about the exact move-immediate encoding and, for the last result, the source register identities; checking the decoded instruction or register-read addresses resolves those details.
