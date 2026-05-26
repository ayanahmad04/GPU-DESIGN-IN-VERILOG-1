# GPU-DESIGN-IN-VERILOG

Small educational GPU building blocks written in **SystemVerilog**. This repo includes:
- An **instruction decoder** (`decoder.sv`)
- A **warp-based register file** with forwarding (`reg_file.sv`)
- An **8-lane SIMT ALU** with lane masking + pipelining (`simt_alu.sv`)
- Corresponding SystemVerilog testbenches (e.g. `*_testbench.sv`)

## Modules Overview

### 1) Instruction Decoder (`decoder.sv`)
**What it does:** Purely combinational decoding of a fixed 32-bit instruction word into control fields.

**Instruction format (fixed):**
- `[31:28]` : `opcode`  (4-bit)
- `[27:24]` : `dst_reg` (4-bit)
- `[23:20]` : `src_a_reg` (4-bit)
- `[19:16]` : `src_b_reg` (4-bit)
- `[15:0]`  : `imm` (16-bit immediate)

**Outputs:**
- `opcode, dst_reg, src_a_reg, src_b_reg, imm`
- Control flags derived from `opcode`:
  - `src_sel` : 0 = use `src_b_reg`, 1 = use `imm`
  - `is_load`  : load from shared memory
  - `is_store` : store to shared memory
  - `is_valid` : 1 when opcode is recognized

### 2) Warp Register File (`reg_file.sv`)
**What it does:** Register file organized by **warp**.

**Default configuration:**
- `NUM_WARPS = 8`
- `NUM_REGS  = 16`
- `DATA_WIDTH = 32`

So the storage is:
- `8 warps × 16 regs × 32-bit` (4096 bits total)

**Ports:**
- Two **combinational read** ports (A and B)
- One **synchronous write** port (on `posedge clk`)

**Write-before-read forwarding:**
If `wr_en` targets the same `(warp, reg)` that is being read by a port in the same cycle, the read returns `wr_data` instead of the old stored value.

### 3) SIMT ALU (`simt_alu.sv`)
**What it does:** 8-lane ALU operating in SIMD/SIMT style with lane masking.

**Default parameters:**
- `NUM_LANES = 8`
- `DATA_WIDTH = 32`

**Key features:**
- **Lane mask** (`lane_mask`):
  - lanes with mask=0 output `0`
- **Two-stage pipelining**:
  - Stage-1 registers inputs/control
  - Stage-2 performs per-lane ALU op and registers `result`
- `valid_out` indicates when `result` is ready (follows the pipeline latency).

**Supported opcodes (4-bit):**
- `0` ADD  : `src_a + src_b`
- `1` SUB  : `src_a - src_b`
- `2` MUL  : `src_a * src_b` (lower 32 bits)
- `3` AND  : `src_a & src_b`
- `4` OR   : `src_a | src_b`
- `5` XOR  : `src_a ^ src_b`
- `6` SLT  : signed compare, output `1` or `0`
- `7` SRL  : logical shift right by `src_b[4:0]`

## Testbenches
Testbenches included in the repo:
- `decoder_testbench.sv`
- `reg_file_testbench.sv`
- `simt_alu_testbench.sv`

## How to Run (generic)
The repo uses SystemVerilog (`.sv`). You can compile and run with a simulator of your choice (e.g., iverilog/verilator/questa).

A typical workflow is:
1. Compile the DUT + its testbench
2. Run the simulation and inspect waveforms / `$display` output

If you tell me which simulator you’re using (iverilog, verilator, etc.), I can provide the exact command(s) for your setup.

## Notes / Educational Intent
This code is intended as a learning-focused GPU datapath slice:
- fixed instruction format
- warp-scope register file
- lane-parallel ALU execution with masking

## License
See `LICENSE`.

