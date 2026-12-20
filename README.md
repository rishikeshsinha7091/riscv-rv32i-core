# RISC-V RV32I Core in Verilog

A RISC-V RV32I processor written from scratch in Verilog, in two versions: a single-cycle core and a 5-stage pipelined core. Both run 37 of the 40 RV32I base instructions (everything except `fence`, `ecall` and `ebreak`). They are verified in simulation with Icarus Verilog and synthesized with Yosys to compare size and logic depth. There is no FPGA or silicon run yet.

The pipelined core has data forwarding, a Write-back bypass, a one-cycle load-use stall and a flush on taken branches and jumps. A testbench runs it side by side with the single-cycle core on 20 programs and compares the final state.

## Pipelined core

[![5-stage pipelined RV32I core: datapath, forwarding and hazard control](docs/pipeline_5_stage.png)](docs/pipeline_5_stage.png)

Click the picture for the full-size version. Purple wires are forwarding and bypass paths, red wires are the hazard controls (stall, redirect, flush). The single-cycle datapath is in [docs/datapath_single_cycle.png](docs/datapath_single_cycle.png).

## Results

| | Single-cycle `core` | 5-stage `core_pipe` |
|---|---|---|
| Cycles on four C programs (`-O1`) | 595 | 863 |
| Cycles per instruction (CPI) | 1.007 | 1.460 |
| Flip-flops (Yosys) | 1,056 | 1,491 |
| Logic cells (Yosys) | 5,269 | 5,488 |
| Logic depth (cells between flip-flops) | 56 | 44 |

The cycle counts come from simulation. The Yosys numbers use generic gates with the two memories as black boxes, so they leave out the memories and are not areas in square micrometres.

- The pipelined core needs 863 cycles instead of 595. Of its 272 extra cycles, 230 are flushes after taken branches and jumps (there is no branch prediction), 30 are load-use stalls and 12 are the pipeline filling.
- Logic depth is not a clock period, and simulation has no gate delays, so this project makes no claim about which core is faster or about any clock frequency. From the cycle counts alone, the pipelined core wins only if its clock period is below about 0.69 of the single-cycle core's (595 / 863). The limits are explained in [docs/details.md](docs/details.md).

## A load-use stall in simulation

[![GTKWave waveform of two load-use stalls](docs/pipe_stall_waveform.png)](docs/pipe_stall_waveform.png)

Two load-use stalls from the `load_use` test program, viewed in GTKWave. While `stall` is high, `pc`, `id_pc` and `id_inst` hold for one extra cycle and a bubble (`ex_pc` = 0) enters Execute. `ex_fwd_a` and `ex_fwd_b` show where Execute takes each operand from: `10` is MEM/WB, `01` is EX/MEM and `00` is the register read in Decode. A second screenshot, [docs/pipe_fill_waveform.png](docs/pipe_fill_waveform.png), shows the pipeline filling: the first instruction moves one stage per clock cycle.

## What is verified

- 17 self-checking testbenches (one for each of 14 modules and three for whole cores), plus a build check for each of the four C programs. `.\sim\run_all.ps1` runs all of them and reports `21 of 21 tests passed`.
- The expected results of the test programs are worked out by hand from the assembly and the C source. They are not copied from the core's output.
- `tb_pipe_vs_single` runs 20 programs (12 assembly, 4 C and 4 written to cause hazards) on both cores and compares the final registers, the data memory and the final PC. It also checks the cycle count of every program against the equation N + 3 + S + 2R (instructions, fill, load-use stalls, taken jumps at 2 cycles each). It makes 209 checks.
- To check that the tests can fail, the design was broken on purpose. Removing the load-use stall made three programs differ. Removing the forwarding from Write-back for one operand made six programs fail.
- Limits: a bug in a module that both cores share cannot show up in the comparison. Those modules have their own testbenches. Random programs have not been run.

## Run it

Requires Icarus Verilog (`iverilog` and `vvp`) on the PATH and Windows PowerShell. From the repository root:

```powershell
.\sim\run_all.ps1
.\sim\run.cmd core_pipe
.\sim\cpi_table.ps1
.\synth\run_synth.ps1
```

- `run_all.ps1` runs every testbench and ends with exit code 0 only if all pass. If the xPack RISC-V GCC 15.2.0-1 is on the PATH it also rebuilds the C programs and checks that the committed hex files match. Without it that check is skipped, and `-Strict` makes a missing compiler a failure.
- `run.cmd NAME` runs one testbench (for example `alu`, `core`, `core_pipe`). The waveform file is written to `sim/` and opens in GTKWave.
- `cpi_table.ps1` prints the cycle-count table for all 19 programs.
- `run_synth.ps1` synthesizes both cores with Yosys. It needs WSL with Ubuntu and `yosys`, and it is not part of `run_all.ps1`.

## Layout

- `rtl/`: synthesizable Verilog
- `tb/`: self-checking testbenches
- `tests/`: assembly test programs (`.asm` and `.hex`), with padded copies for the pipeline and programs written to cause hazards
- `sw/`: C test programs, start-up code, linker script and build script
- `sim/`: test runner scripts
- `synth/`: the Yosys script and its committed results
- `docs/`: diagrams, waveform screenshots, the design log and the details file

Module hierarchy:

```
core.v        single-cycle core
  pc_reg  imem  control  regfile  immgen  alu  store_align  dmem  load_align
core_pipe.v   5-stage core: the same nine modules, plus
  pipe_reg (four instances)  fwd_unit  hazard_unit
```

`mux2` and `dff_sync_reset` are small modules with their own testbenches that the cores do not use.

## What it does not do

- `fence`, `ecall` and `ebreak` are not implemented, so there are 37 of the 40 instructions. `ecall` and `ebreak` need a trap mechanism with control and status registers, which this project does not have. The core ignores all three.
- No multiply or divide, no interrupts, no exceptions and no handling of misaligned accesses.
- The memories are simple models of 1024 words each, with a combinational read.
- There is no branch prediction.
- No FPGA run, no place and route, no clock frequency and no power numbers.
- Possible later work, not started: an FPGA run, and branch prediction to cut the flush cycles.

## More

- [docs/details.md](docs/details.md): modules, test programs, hazard handling, verification, cycle counts, synthesis and design notes
- [docs/design-log.md](docs/design-log.md): the design log, with numbered entries for the decisions made and why

## Tools

Verilog simulated with Icarus Verilog, waveforms in GTKWave, assembly assembled with RARS, C compiled with the xPack GNU RISC-V Embedded GCC 15.2.0-1, synthesis with Yosys 0.52 (run in WSL Ubuntu), and PowerShell scripts for the runners.
