# swynex_wirte_verilog_task_02
# Task 02 - Write Verilog

**Program:** VLSI Design Internship, Swynex Technologies (Curriculum V2, project-based learning)
**Project:** Digital controller (simulated)
**Data:** All inputs are synthetic practice data. No credentials, personal data or real systems are used.

## 1. Objective
Write synthesizable Verilog for the digital controller specified in Task 01, record the assumptions and decisions, and demonstrate that the result works with a self-checking testbench and validation evidence.

## 2. Folder contents

| File | Purpose |
|---|---|
| `verilog/digital_controller.v` | Verilog-2001 design (the working output) |
| `verilog/tb_digital_controller.v` | Self-checking testbench |
| `verilog/sim_log.txt` | Simulation log (validation evidence) |
| `verilog/tb_digital_controller.vcd` | Waveform dump (open in GTKWave for screenshots) |
| `practice-data-original.csv` | Original practice input, kept unchanged |
| `truth_table.csv` | Truth table from Task 01, used as the specification |

## 3. Specification used (from Task 01)
```
output = (NOT reset) AND enable AND input_a AND input_b
```
Of the 16 practice cases, the expected output is 1 only for T08 (reset=0, enable=1, input_a=1, input_b=1). Reset overrides every other input.

## 4. Assumptions and decisions
- Single clock; inputs are sampled on the rising edge.
- Reset is **active-high** and **synchronous**, chosen because it keeps the design simple and avoids asynchronous recovery issues.
- Reset has **priority** over enable, input_a and input_b.
- The output is **registered** (`output reg out`), so it updates on the clock edge after the inputs are sampled.
- Plain Verilog-2001 is used (`wire`, `reg`, `always @(posedge clk)`) so it works in any simulator.
- Non-blocking assignments (`<=`) are used in the clocked block.
- A missing input is modelled as `x` and is never silently replaced by 0.
- Only the supplied practice data is used.

## 5. Design summary
The module `digital_controller` has inputs `clk`, `reset`, `enable`, `input_a`, `input_b` and one registered output `out`. On each rising clock edge, if reset is high the output is cleared to 0. Otherwise the output takes the value of enable AND input_a AND input_b.

## 6. Testbench summary
The testbench generates a 100 MHz clock and uses a task that applies the inputs on the falling edge and checks the output just after the rising edge. It first runs all 16 practice cases (T01 to T16) against the expected_output column. It then runs three validation cases and finishes by printing `ALL TESTS PASSED` or `TESTS FAILED`.

## 7. Validation results
All three validation cases passed. VT01 (normal input 0,1,1,1) was expected to give output 1 and gave 1. VT02 (missing input, input_b = `x`) was expected to give `x` rather than a silent 0, and it did. VT03 (constraint conflict, enable=1 with reset=1) was expected to give 0 because reset has priority, and it did. All 16 practice cases matched expected_output. In total the simulation ran 19 checks with 0 errors (`verilog/sim_log.txt`).

## 8. How to reproduce
Requires Icarus Verilog (or another Verilog simulator) and optionally GTKWave.

```
cd verilog
iverilog -o sim digital_controller.v tb_digital_controller.v
vvp sim
gtkwave tb_digital_controller.vcd
```

## 9. Tools
Icarus Verilog (`iverilog`, `vvp`), GTKWave, a text editor.

## 10. Limitations
- Verification is by RTL simulation only. There is no synthesis, timing analysis or hardware test.
- The dataset has no clock or timing information, so the synchronous reset and registered output are assumptions.
- A 1-bit signal cannot hold an out-of-range value such as 2, so the constraint test uses a reset/enable conflict instead.
- Missing-input behaviour (`x` propagation) applies to simulation; real hardware has no `x` state.
- The practice data was transcribed from a screenshot; compare it with the originally supplied file.

