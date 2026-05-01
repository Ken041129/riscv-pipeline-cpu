# RISC-V Pipeline CPU — Design Specification

## 1. Overview

A 5-stage pipelined CPU implementing the RV32I base integer instruction set, with separate instruction and data caches and AXI-Lite peripherals.

## 2. ISA

- **Supported**: RV32I base integer instruction set
- **Not supported (this version)**: M (mul/div), A (atomic), F/D (float), C (compressed), CSR, exceptions
- **Reset vector**: `0x0000_0000`
- **Endianness**: little-endian

## 3. Pipeline

5 classic stages:

| Stage | Function |
|-------|----------|
| IF    | Instruction fetch from I-cache, PC update |
| ID    | Decode, register file read |
| EX    | ALU operation, branch resolution |
| MEM   | Data memory access via D-cache |
| WB    | Write back to register file |

**Hazard handling**:

- Data hazards: forwarding from EX/MEM and MEM/WB to EX
- Load-use hazard: 1-cycle stall (detected in ID)
- Control hazards: predict-not-taken, flush 2 instructions on misprediction

## 4. Memory Map

| Address Range            | Size  | Usage              |
|--------------------------|-------|--------------------|
| `0x0000_0000`–`0x0000_FFFF` | 64 KB | Instruction memory |
| `0x1000_0000`–`0x1000_FFFF` | 64 KB | Data memory        |
| `0x2000_0000`–`0x2000_000F` | 16 B  | UART (Week 7+)     |

## 5. Module List (preliminary)

To be refined as design progresses.

- `pc.v` — Program counter
- `if_stage.v` — Instruction fetch stage
- `id_stage.v` — Decode stage
- `ex_stage.v` — Execute stage
- `mem_stage.v` — Memory stage
- `wb_stage.v` — Writeback stage
- `regfile.v` — 32×32 register file
- `alu.v` — Arithmetic/logic unit
- `decoder.v` — Instruction decoder
- `hazard_unit.v` — Hazard detection
- `forwarding_unit.v` — Forwarding logic
- `imem.v` / `dmem.v` — Memory models (will be replaced by caches in Week 4)

## 6. References

- Patterson & Hennessy, *Computer Organization and Design*, RISC-V edition
- RISC-V Unprivileged ISA Specification (https://riscv.org/specifications/)
- ETH DDCA course materials